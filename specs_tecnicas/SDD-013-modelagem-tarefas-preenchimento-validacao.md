# SDD-013 — Modelagem de Tarefas de Preenchimento e Validação

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-013 |
| Título | Modelagem de Tarefas de Preenchimento e Validação |
| Versão | 2.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

> **Harmonização (ver [SDD-000 §7](./SDD-000-introducao.md)):** esta SDD é a **dona canônica** apenas da tabela **`task`**. As tabelas `user` ([SDD-011](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)), `user_local_indicator` ([SDD-012](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)) e `reporting_period` ([SDD-017](./SDD-017-modelagem-periodos-fechamento-anual.md)) são definidas em suas SDDs donas e aqui apenas referenciadas. O `reporting_period` é **mensal** (`year`, `month`, `status`).

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE é construído a partir de registros de consumo mensais por indicador e BU. Sem uma camada de tarefas:

- Não há visibilidade de quem é responsável por preencher ou validar cada indicador em cada período.
- Fica impossível acompanhar o progresso do fechamento mensal.
- Ações de preenchimento e validação se perdem sem rastro de responsável e estado.
- Não é possível gerar alertas de atraso e dashboards operacionais.

### 1.2 Solução

Modelar a tabela **`task`**, derivada de uma associação `user_local_indicator` (SDD-012) para um `reporting_period` (SDD-017). Cada tarefa tem tipo (`fill`, `validate`) e status de workflow. A geração de tarefas e o fluxo funcional completo estão na [SDD-118](./SDD-118-rf-tarefas-preenchimento-validacao.md).

## 2. Comportamento Esperado

### 2.1 Regras de Negócio (Task)

- É derivada de uma `user_local_indicator` ativa e de um `reporting_period`.
- `type` ∈ {`fill`, `validate`}.
- `status` ∈ {`pending`, `in_progress`, `filled`, `validated`, `rejected`, `cancelled`} (canônico — ver [SDD-000 §7.6](./SDD-000-introducao.md)).
  - Tarefa `fill` é criada quando `user_local_indicator.can_fill = 1`.
  - Tarefa `validate` é criada quando `user_local_indicator.can_validate = 1`.
- A combinação (`user_local_indicator_id`, `reporting_period_id`, `type`) é única.
- `completed_at` é preenchido quando a tarefa atinge estado terminal de conclusão (`validated`).
- `comment` (texto) registra o motivo de uma reprovação.
- Não é possível alterar `type` nem `reporting_period_id` após a criação.
- `created_at`/`updated_at` são preenchidos pelo servidor.

### 2.2 Geração Automática de Tarefas

A geração é detalhada na [SDD-118](./SDD-118-rf-tarefas-preenchimento-validacao.md). Em resumo (`POST /reporting-periods/{id}/generate-tasks`):

1. Para cada `user_local_indicator` ativa (`is_active = 1`) cujo `LocalIndicator` esteja ativo:
   - Cria tarefa `fill` se `can_fill = 1` (se ainda não existir).
   - Cria tarefa `validate` se `can_validate = 1` (se ainda não existir).
2. Tarefas existentes não são recriadas; a geração é idempotente.
3. Retorna a quantidade criada por tipo.

### 2.3 Transições de Status

| De / Para | `pending` | `in_progress` | `filled` | `validated` | `rejected` | `cancelled` |
|-----------|-----------|---------------|----------|-------------|------------|-------------|
| `pending` | — | Sim | Sim | Não | Não | Sim |
| `in_progress` | Sim | — | Sim | Não | Não | Sim |
| `filled` | Sim | Não | — | Sim | Sim | Sim |
| `validated` | Não | Não | Não | — | Não | Não |
| `rejected` | Sim | Sim | Não | Não | — | Sim |
| `cancelled` | Sim | Não | Não | Não | Não | — |

- `validated` é terminal. `cancelled` pode ser reaberto para `pending`.

### 2.4 Integrações

- `task` referencia `user_local_indicator` (SDD-012) e `reporting_period` (SDD-017).
- O status das tarefas alimenta views (SDD-010), alertas e dashboards (SDD-124).

## 3. Modelagem de Dados

### 3.1 Tabelas referenciadas (não redefinidas aqui)

| Tabela | SDD dona | Observação |
|--------|----------|-----------|
| `user` | [SDD-011](./SDD-011-modelagem-usuarios-perfis-autenticacao.md) | Identidade do responsável. |
| `user_local_indicator` | [SDD-012](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md) | Associação preenchedor/validador (`can_fill`/`can_validate`/`is_active`). |
| `reporting_period` | [SDD-017](./SDD-017-modelagem-periodos-fechamento-anual.md) | Período **mensal** (`year`, `month`, `status`). |

### 3.2 Tabela `task` (canônica)

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `user_local_indicator_id` | `Integer` | Sim | FK → `user_local_indicator.id`, `RESTRICT` | Associação responsável. |
| `reporting_period_id` | `Integer` | Sim | FK → `reporting_period.id`, `RESTRICT` | Período de reporte (mensal). |
| `type` | `String` | Sim | não nulo | `fill` ou `validate`. |
| `status` | `String` | Sim | default="pending" | Status do workflow (ver 2.1). |
| `comment` | `String` | Não | nullable | Comentário (ex.: motivo de reprovação). |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Última atualização. |
| `completed_at` | `DateTime` | Não | nullable | Data de conclusão (`validated`). |
| `notes` | `String` | Não | nullable | Notas. |

**Constraints adicionais:**
- `UniqueConstraint("user_local_indicator_id", "reporting_period_id", "type")`.
- Check constraint para `type` ∈ {`fill`, `validate`}.
- Check constraint para `status` no conjunto canônico.

**Relacionamentos:**
- `user_local_indicator` → `UserLocalIndicator` (N:1).
- `reporting_period` → `ReportingPeriod` (N:1).

### 3.3 Diagrama Conceitual

```text
+----------------+      +------------------+      +-----------------+
| ReportingPeriod|<---->| Task             |<---->| UserLocalIndicator  |
| (year, month)  | 1:N  | (type, status)   | N:1  | (can_fill/valid)|
+----------------+      +------------------+      +-----------------+
                                                     |          |
                                                     v          v
                                               +--------+  +-----------+
                                               | User   |  | LocalIndicator|
                                               +--------+  +-----------+
```

## 4. API / Interface

Os endpoints operacionais de tarefas (listagem, ações de workflow, dashboard) estão na [SDD-118](./SDD-118-rf-tarefas-preenchimento-validacao.md). Endpoints de modelagem básica:

| Endpoint | Descrição |
|----------|-----------|
| `GET /tasks` | Lista tarefas. Filtros: `user_local_indicator_id`, `reporting_period_id`, `type`, `status`, `user_id`, `local_indicator_id`. |
| `GET /tasks/{id}` | Retorna uma tarefa. |
| `POST /reporting-periods/{id}/generate-tasks` | Geração automática de tarefas para o período. |

### 4.1 Schemas

- `TaskBase`: `user_local_indicator_id`, `reporting_period_id`, `type`, `status`, `notes`.
- `TaskResponse`: `id`, campos do base, `comment`, `created_at`, `updated_at`, `completed_at`.

## 5. Indicações de Testes

- Geração cria `fill`/`validate` conforme `can_fill`/`can_validate`; idempotente.
- Unicidade (`user_local_indicator_id`, `reporting_period_id`, `type`).
- Transições conforme a matriz; `validated` terminal; `cancelled → pending` permitido.
- Excluir `user_local_indicator` com tarefas → `RESTRICT` (409).
- Excluir `reporting_period` com tarefas → `RESTRICT` (409).
- `type`/`status` inválidos → 422.

## 6. Critérios de Aceitação

- [ ] `task` referencia `user_local_indicator` e `reporting_period` (mensal).
- [ ] Tarefas são geradas a partir das associações ativas, de forma idempotente.
- [ ] Cada associação/período/tipo gera no máximo uma tarefa.
- [ ] Status segue o conjunto e as transições canônicas.
- [ ] Exclusões protegem tarefas dependentes.

## 7. Dependências

- [SDD-000 — Introdução e Modelo Canônico](./SDD-000-introducao.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-012 — Associações Usuário-BU e Usuário-LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)
- [SDD-017 — Períodos e Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md)
- [SDD-118 — RF: Tarefas de Preenchimento e Validação](./SDD-118-rf-tarefas-preenchimento-validacao.md)

## 8. Decisões de Design

- **`task` derivada de `user_local_indicator` + `reporting_period`:** separa a responsabilidade fixa do trabalho por período.
- **Dois tipos (`fill`, `validate`):** suporta fluxo de aprovação em dois estágios.
- **Status canônico com `filled`/`validated`/`rejected`:** alinhado ao workflow funcional da SDD-118 (em vez do antigo `completed`).
- **Sem redefinição de `user`/`user_local_indicator`/`reporting_period`:** evita divergências entre SDDs.
- **Geração idempotente e acionável por endpoint:** permite reprocessar sem duplicar.

## 9. Exemplos

### 9.1 Gerar tarefas para o período

```http
POST /reporting-periods/7/generate-tasks
```

Resposta:
```json
{ "created_fill": 12, "created_validate": 8, "total": 20 }
```

### 9.2 Tarefa

```json
{
  "id": 123,
  "user_local_indicator_id": 55,
  "reporting_period_id": 7,
  "type": "fill",
  "status": "pending",
  "created_at": "2026-06-01T08:00:00Z"
}
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Modelagem inicial de ReportingPeriod, User, UserLocalIndicator e Task. |
| 2.0 | 2026-06-15 | Harmonização (SDD-000 §7): `task` passa a ser a única tabela canônica desta SDD; `user`, `user_local_indicator` e `reporting_period` passam a ser referenciados das SDDs 011/012/017; status da tarefa alinhado ao conjunto canônico (`filled`/`validated`/`rejected`). |
