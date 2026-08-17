# SDD-010 — Modelagem de Views de Auditoria, Tarefas e Status de Preenchimento

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-010 |
| Título | Modelagem de Views de Auditoria, Tarefas e Status de Preenchimento |
| Versão | 1.2 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

> **Harmonização (ver [SDD-000 §7](./SDD-000-introducao.md)):** a associação canônica usuário↔indicador é **`user_local_indicator`** (`can_fill`/`can_validate`); a tabela `local_indicator_assignment` foi descontinuada. O `reporting_period` é **mensal** (`year`, `month`, `status`): nas colunas das views, `period` corresponde a `month` e `period_type` é sempre `monthly` (mantidos por compatibilidade de nomenclatura).

## 1. Contexto e Motivação

### 1.1 Dor

O sistema de inventário de GEE acumula dados operacionais, tarefas, evidências e logs de auditoria em tabelas transacionais. Sem views consolidadas:

- Gestores e auditores precisam montar consultas ad-hoc complexas para acompanhar o andamento do preenchimento.
- Não há visibilidade clara de tarefas pendentes, evidências ausentes ou registros aguardando validação.
- O histórico de auditoria fica disperso, dificultando a análise de atividades por usuário ou período.
- Dashboards e relatórios repetem a mesma lógica de agregação, gerando inconsistências e duplicação de código.

### 1.2 Solução

Criar um conjunto de views materializadas ou virtuais no banco de dados para consolidar informações de workflow, auditoria e qualidade dos dados. As views definidas nesta SDD são consumidas por dashboards, alertas, notificações e relatórios de auditoria.

As views principais são:

- **`vw_tasks_pending`**: tarefas de preenchimento e validação pendentes ou em andamento, com responsável, indicador e período.
- **`vw_evidence_missing`**: indicadores e registros de emissão que não possuem evidências esperadas para um determinado período.
- **`vw_records_pending_validation`**: registros de emissão já preenchidos que ainda não foram validados.
- **`vw_audit_events_by_user`**: resumo de eventos de auditoria agrupados por usuário, ação e período.
- **`vw_fill_status_by_period`**: taxa de preenchimento e validação por período, unidade de negócio e indicador.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### Geral

- As views são **somente leitura** para a API e aplicações clientes.
- A lógica das views deve refletir as regras das tabelas de origem ([SDD-013](./SDD-013-modelagem-tarefas-preenchimento-validacao.md), [SDD-014](./SDD-014-modelagem-evidencias.md), [SDD-015](./SDD-015-modelagem-logs-auditoria.md)).
- Quando houver incompatibilidade entre modelos de `reporting_period`, a view deve preferir a granularidade mensal quando aplicável.
- Filtros comuns (`year`, `business_unit_id`, `user_id`, `status`) devem ser passíveis de indexação pelas tabelas de origem.

#### vw_tasks_pending

- Lista tarefas (`task`) com `status` diferente de `completed` e `cancelled`.
- Exibe dados do responsável (`user`), da associação (`user_local_indicator`) e do indicador (`local_indicator`).
- Inclui a quantidade de dias desde a criação da tarefa (`days_open`).
- Pode ser filtrada por `user_id`, `business_unit_id`, `reporting_period_id`, `type` e `status`.

#### vw_evidence_missing

- Identifica `LocalIndicator` ou `EmissionRecord` sem evidências (`evidence`) para o período esperado.
- Considera a granularidade (`monthly`/`annual`) definida na tabela `evidence`.
- Exibe contagem esperada vs. existente de evidências.
- Pode ser filtrada por `year`, `month`, `business_unit_id`, `local_indicator_id` e `granularity`.

#### vw_records_pending_validation

- Lista `EmissionRecord` que possuem valor informado mas ainda não foram validados (ausência de tarefa de validação concluída ou flag de validação pendente).
- Exibe preenchedor, validador designado, valor, unidade e CO₂e calculado.
- Pode ser filtrada por `year`, `month`, `business_unit_id`, `local_indicator_id` e `validator_user_id`.

#### vw_audit_events_by_user

- Consolida eventos de `audit_event` agrupados por `user_id`, `action` e período (dia/mês/ano).
- Exibe quantidade de eventos, primeiro e último evento do agrupamento.
- Útil para relatórios de produtividade, investigações e conformidade.
- Pode ser filtrada por `user_id`, `action`, `entity_type` e intervalo de `timestamp`.

#### vw_fill_status_by_period

- Agrega tarefas por `reporting_period`, `business_unit` e `local_indicator`.
- Calcula total de tarefas, pendentes, concluídas e taxas percentuais de preenchimento e validação.
- Pode ser filtrada por `year`, `period`, `business_unit_id` e `local_indicator_id`.

### 2.2 Fluxos de Uso

#### Acompanhamento operacional

1. Um gestor consulta `vw_fill_status_by_period` para identificar BUs ou indicadores atrasados.
2. A partir do resultado, filtra `vw_tasks_pending` para ver as tarefas abertas e seus responsáveis.
3. Se necessário, verifica `vw_evidence_missing` para confirmar se faltam comprovantes.

#### Auditoria e conformidade

1. Um auditor consulta `vw_audit_events_by_user` para listar ações de um usuário em um período.
2. Cruza com `vw_records_pending_validation` para identificar registros que ainda carecem de aprovação.
3. Verifica `vw_evidence_missing` para validar a existência de documentos comprobatórios.

### 2.3 Fluxos de Erro

- View referenciando coluna inexistente em tabela de origem → falha na criação/atualização da view (DDL deve ser revisada).
- Mudança de schema nas tabelas de origem sem atualização da view → retorno inconsistente ou erro em tempo de execução; exige versionamento conjunto.
- Filtro por coluna não indexada em volume alto → lentidão; recomenda-se criar índices de apoio nas tabelas de origem.

## 3. Modelagem de Dados

### 3.1 Visão Geral das Views

| View | Domínio | Tabelas de Origem |
|------|---------|-------------------|
| `vw_tasks_pending` | Tarefas abertas | `task`, `user_local_indicator`, `local_indicator`, `user`, `reporting_period`, `business_unit` |
| `vw_evidence_missing` | Evidências ausentes | `local_indicator`, `emission_record`, `evidence`, `business_unit` |
| `vw_records_pending_validation` | Validação pendente | `emission_record`, `local_indicator`, `user`, `business_unit`, `task` |
| `vw_audit_events_by_user` | Atividade de auditoria | `audit_event`, `user` |
| `vw_fill_status_by_period` | Status consolidado | `task`, `user_local_indicator`, `local_indicator`, `reporting_period`, `business_unit` |

### 3.2 View `vw_tasks_pending`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `task_id` | `Integer` | Identificador da tarefa. |
| `user_id` | `Integer` | Identificador do responsável. |
| `user_name` | `String` | Nome do responsável. |
| `user_email` | `String` | E-mail do responsável. |
| `local_indicator_id` | `Integer` | Identificador do indicador. |
| `local_indicator_name` | `String` | Nome do indicador. |
| `business_unit_id` | `Integer` | Identificador da BU. |
| `business_unit_name` | `String` | Nome da BU. |
| `reporting_period_id` | `Integer` | Identificador do período. |
| `year` | `Integer` | Ano do período. |
| `period` | `Integer` | Período (mês, trimestre ou ano). |
| `period_type` | `String` | Tipo do período (`monthly`, `quarterly`, `annual`). |
| `task_type` | `String` | Tipo da tarefa (`fill`, `validate`). |
| `task_status` | `String` | Status atual (`pending`, `in_progress`). |
| `created_at` | `DateTime` | Data de criação da tarefa. |
| `days_open` | `Integer` | Dias desde a criação da tarefa. |

**Filtros sugeridos:** `user_id`, `business_unit_id`, `reporting_period_id`, `task_type`, `task_status`, `year`.

### 3.3 View `vw_evidence_missing`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `entity_type` | `String` | Tipo da entidade (`local_indicator`, `emission_record`). |
| `entity_id` | `Integer` | Identificador da entidade. |
| `local_indicator_id` | `Integer` | Indicador relacionado. |
| `local_indicator_name` | `String` | Nome do indicador. |
| `business_unit_id` | `Integer` | Identificador da BU. |
| `business_unit_name` | `String` | Nome da BU. |
| `year` | `Integer` | Ano de referência. |
| `month` | `Integer` | Mês de referência (quando aplicável). |
| `granularity` | `String` | Granularidade esperada (`monthly`, `annual`). |
| `expected_evidence` | `Integer` | Quantidade mínima esperada de evidências (default 1). |
| `actual_evidence` | `Integer` | Quantidade de evidências encontradas. |
| `missing_count` | `Integer` | Diferença entre esperado e existente. |

**Filtros sugeridos:** `year`, `month`, `business_unit_id`, `local_indicator_id`, `granularity`, `entity_type`.

### 3.4 View `vw_records_pending_validation`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `emission_record_id` | `Integer` | Identificador do registro de emissão. |
| `local_indicator_id` | `Integer` | Indicador relacionado. |
| `local_indicator_name` | `String` | Nome do indicador. |
| `business_unit_id` | `Integer` | Identificador da BU. |
| `business_unit_name` | `String` | Nome da BU. |
| `year` | `Integer` | Ano de referência. |
| `month` | `Integer` | Mês de referência. |
| `value` | `Numeric` | Valor informado. |
| `unit` | `String` | Unidade de medida. |
| `calculated_co2e` | `Numeric` | CO₂e calculado (quando aplicável). |
| `filler_user_id` | `Integer` | Identificador do preenchedor. |
| `filler_user_name` | `String` | Nome do preenchedor. |
| `validator_user_id` | `Integer` | Identificador do validador designado. |
| `validator_user_name` | `String` | Nome do validador designado. |
| `validation_status` | `String` | Estado da validação (`pending`, `in_progress`). |

**Filtros sugeridos:** `year`, `month`, `business_unit_id`, `local_indicator_id`, `validator_user_id`, `validation_status`.

### 3.5 View `vw_audit_events_by_user`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `user_id` | `Integer` | Identificador do usuário. |
| `user_name` | `String` | Nome do usuário. |
| `action` | `String` | Ação executada. |
| `entity_type` | `String` | Tipo da entidade afetada. |
| `event_count` | `Integer` | Quantidade de eventos no agrupamento. |
| `first_event_at` | `DateTime` | Data/hora do primeiro evento. |
| `last_event_at` | `DateTime` | Data/hora do último evento. |
| `period_year` | `Integer` | Ano do período de agrupamento. |
| `period_month` | `Integer` | Mês do período de agrupamento. |

**Filtros sugeridos:** `user_id`, `action`, `entity_type`, `period_year`, `period_month`, intervalo entre `first_event_at` e `last_event_at`.

### 3.6 View `vw_fill_status_by_period`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `reporting_period_id` | `Integer` | Identificador do período. |
| `year` | `Integer` | Ano do período. |
| `period` | `Integer` | Período (mês, trimestre ou ano). |
| `period_type` | `String` | Tipo do período. |
| `business_unit_id` | `Integer` | Identificador da BU. |
| `business_unit_name` | `String` | Nome da BU. |
| `local_indicator_id` | `Integer` | Identificador do indicador. |
| `local_indicator_name` | `String` | Nome do indicador. |
| `total_tasks` | `Integer` | Total de tarefas geradas. |
| `pending_tasks` | `Integer` | Tarefas pendentes ou em andamento. |
| `completed_tasks` | `Integer` | Tarefas concluídas. |
| `cancelled_tasks` | `Integer` | Tarefas canceladas. |
| `fill_rate` | `Numeric` | Percentual de tarefas de preenchimento concluídas. |
| `validation_rate` | `Numeric` | Percentual de tarefas de validação concluídas. |

**Filtros sugeridos:** `year`, `period`, `business_unit_id`, `local_indicator_id`, `period_type`.

### 3.7 Diagrama Conceitual

```text
+-------------------+       +-------------------+       +-------------------+
| vw_tasks_pending  |       | vw_fill_status_   |       | vw_records_       |
|                   |       | by_period         |       | pending_validation|
+-------------------+       +-------------------+       +-------------------+
          |                           |                           |
          v                           v                           v
+-------------------+       +-------------------+       +-------------------+
| task              |       | task              |       | emission_record   |
| user_local_indicator   |       | user_local_indicator   |       | local_indicator        |
| local_indicator        |       | local_indicator        |       | user              |
| user              |       | reporting_period  |       | business_unit     |
| reporting_period  |       | business_unit     |       +-------------------+
| business_unit     |       +-------------------+
+-------------------+

+-------------------+       +-------------------+
| vw_evidence_      |       | vw_audit_events_  |
| missing           |       | by_user           |
+-------------------+       +-------------------+
          |                           |
          v                           v
+-------------------+       +-------------------+
| local_indicator        |       | audit_event       |
| emission_record   |       | user              |
| evidence          |       +-------------------+
| business_unit     |
+-------------------+
```

## 4. API / Interface

### 4.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /views/tasks-pending` | Retorna conteúdo de `vw_tasks_pending` com filtros. |
| `GET /views/evidence-missing` | Retorna conteúdo de `vw_evidence_missing` com filtros. |
| `GET /views/records-pending-validation` | Retorna conteúdo de `vw_records_pending_validation` com filtros. |
| `GET /views/audit-events-by-user` | Retorna conteúdo de `vw_audit_events_by_user` com filtros. |
| `GET /views/fill-status-by-period` | Retorna conteúdo de `vw_fill_status_by_period` com filtros. |

- Todos os endpoints são **somente leitura**.
- Paginação obrigatória (padrão: 50 registros por página).
- Respeita as regras de autorização por BU ([SDD-011](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)) e por perfil.

### 4.2 Schemas

- `TaskPendingView`: espelha as colunas de `vw_tasks_pending`.
- `EvidenceMissingView`: espelha as colunas de `vw_evidence_missing`.
- `RecordPendingValidationView`: espelha as colunas de `vw_records_pending_validation`.
- `AuditEventByUserView`: espelha as colunas de `vw_audit_events_by_user`.
- `FillStatusByPeriodView`: espelha as colunas de `vw_fill_status_by_period`.

## 5. Indicações de Testes

### 5.1 Estrutura das Views

- Cada view pode ser criada via DDL sem erros de sintaxe.
- As colunas retornadas possuem nomes e tipos compatíveis com os schemas da API.
- Alterações nas tabelas de origem (adição/renomeação de colunas) exigem migração correspondente da view.

### 5.2 vw_tasks_pending

- Tarefa `completed` não aparece na view.
- Tarefa `cancelled` não aparece na view.
- Tarefas `pending` e `in_progress` aparecem corretamente.
- `days_open` é calculado com base em `created_at`.
- Filtro por `user_id` retorna apenas tarefas do responsável.
- Filtro por `business_unit_id` retorna apenas tarefas da BU informada.

### 5.3 vw_evidence_missing

- `LocalIndicator` sem evidências para o ano/mês aparece na view com `missing_count > 0`.
- `EmissionRecord` sem evidências aparece na view.
- Evidência anual (`granularity = annual`) sem `month` é considerada corretamente.
- Evidência mensal (`granularity = monthly`) exige correspondência de `month`.
- Entidades com evidências suficientes não aparecem na view.

### 5.4 vw_records_pending_validation

- Registro sem tarefa de validação concluída aparece na view.
- Registro já validado não aparece na view.
- Filtro por `validator_user_id` retorna apenas registros daquele validador.
- Campos `value`, `unit` e `calculated_co2e` refletem o estado atual do `EmissionRecord`.

### 5.5 vw_audit_events_by_user

- Eventos são agrupados corretamente por `user_id`, `action`, `entity_type` e período.
- `event_count` corresponde ao número de registros no agrupamento.
- `first_event_at` e `last_event_at` refletem os extremos do intervalo.
- Eventos com `user_id = null` aparecem em agrupamento separado (ações de sistema).

### 5.6 vw_fill_status_by_period

- Período sem tarefas aparece com `total_tasks = 0` e taxas zeradas (se incluído via `LEFT JOIN`).
- Taxas de preenchimento e validação são calculadas corretamente (`completed / total * 100`).
- Tarefas canceladas são contabilizadas em `cancelled_tasks` mas não influenciam as taxas de conclusão.
- Filtro por `business_unit_id` restringe os indicadores da BU.

### 5.7 Performance

- Consultas com filtros por `year`, `business_unit_id` e `user_id` executam em tempo aceitável (< 1s para volume médio).
- Recomenda-se criar índices em `task(status, type)`, `evidence(year, month, local_indicator_id, emission_record_id)`, `audit_event(user_id, action, timestamp)` e `emission_record(year, month, business_unit_id)`.

## 6. Critérios de Aceitação

- [ ] As cinco views (`vw_tasks_pending`, `vw_evidence_missing`, `vw_records_pending_validation`, `vw_audit_events_by_user`, `vw_fill_status_by_period`) estão criadas no banco de dados.
- [ ] Cada view expõe as colunas documentadas na seção 3.
- [ ] As views são somente leitura para a API e aplicações clientes.
- [ ] `vw_tasks_pending` lista apenas tarefas pendentes ou em andamento.
- [ ] `vw_evidence_missing` identifica indicadores e registros sem evidências esperadas.
- [ ] `vw_records_pending_validation` lista registros preenchidos aguardando validação.
- [ ] `vw_audit_events_by_user` consolida eventos de auditoria por usuário e período.
- [ ] `vw_fill_status_by_period` calcula corretamente as taxas de preenchimento e validação.
- [ ] Endpoints de leitura retornam resultados paginados e respeitam filtros.
- [ ] A criação/alteração das views é versionada junto com as tabelas de origem.

## 7. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md) — convenções e glossário.
- [SDD-002 — Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md) — tabela `business_unit`.
- [SDD-008 — Indicadores](./SDD-008-modelagem-indicadores.md) — tabela `local_indicator`.
- [SDD-009 — Registros de Consumo e Resultados de Emissão](./SDD-009-modelagem-registros-resultados.md) — tabela `emission_record`.
- [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md) — tabela `user`, perfis e autorização.
- [SDD-012 — Modelagem de Associações Usuário-BU e Usuário-LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md) — associação `user_business_unit` e `local_indicator_assignment`.
- [SDD-013 — Modelagem de Tarefas de Preenchimento e Validação](./SDD-013-modelagem-tarefas-preenchimento-validacao.md) — tabelas `task`, `reporting_period`, `user_local_indicator`.
- [SDD-014 — Modelagem de Evidências](./SDD-014-modelagem-evidencias.md) — tabela `evidence`.
- [SDD-015 — Modelagem de Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md) — tabela `audit_event`.
- [SDD-017 — Modelagem de Períodos e Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md) — regras de fechamento e status de `reporting_period`.
- [SDD-018 — Modelagem de Notificações e E-mail](./SDD-018-modelagem-notificacoes-email.md) — notificações podem ser disparadas a partir das views (alertas de atraso, evidências ausentes).

## 8. Decisões de Design

- **Views em vez de tabelas agregadas:** evita redundância de dados e simplifica a manutenção; a lógica fica centralizada no banco.
- **Views virtuais vs. materializadas:** por padrão, as views são virtuais. Para volumes muito grandes ou dashboards de alta frequência, pode-se evoluir para views materializadas com refresh periódico.
- **Somente leitura:** as views não devem ser alvo de `INSERT`, `UPDATE` ou `DELETE` pela aplicação; toda a mutação ocorre nas tabelas de origem.
- **Campos derivados de `reporting_period`:** a granularidade pode ser mensal, trimestral ou anual, dependendo do modelo vigente. As views expõem `period` e `period_type` de forma genérica para acomodar variações futuras.
- **`missing_count` em `vw_evidence_missing`:** representa a diferença entre evidências esperadas (default 1) e encontradas; pode ser estendido no futuro para regras de múltiplas evidências por entidade.
- **Cálculo de taxas em `vw_fill_status_by_period`:** tarefas canceladas são contabilizadas separadamente mas não entram no denominador das taxas de conclusão, para não distorcer o indicador.
- **Agrupamento mensal em `vw_audit_events_by_user`:** permite análise de produtividade e padrões de uso; pode ser estendido para agrupamento diário ou anual conforme necessidade.

## 9. Exemplos

### 9.1 Consultar tarefas pendentes de um usuário

```http
GET /views/tasks-pending?user_id=42&status=pending
```

Resposta:
```json
[
  {
    "task_id": 101,
    "user_id": 42,
    "user_name": "Maria Silva",
    "user_email": "maria.silva@empresa.com",
    "local_indicator_id": 7,
    "local_indicator_name": "Consumo de Energia - Fábrica Norte",
    "business_unit_id": 3,
    "business_unit_name": "Fábrica Norte",
    "reporting_period_id": 12,
    "year": 2026,
    "period": 5,
    "period_type": "monthly",
    "task_type": "fill",
    "task_status": "pending",
    "created_at": "2026-05-01T08:00:00Z",
    "days_open": 14
  }
]
```

### 9.2 Consultar evidências ausentes

```http
GET /views/evidence-missing?year=2026&month=5&business_unit_id=3
```

Resposta:
```json
[
  {
    "entity_type": "emission_record",
    "entity_id": 2050,
    "local_indicator_id": 7,
    "local_indicator_name": "Consumo de Energia - Fábrica Norte",
    "business_unit_id": 3,
    "business_unit_name": "Fábrica Norte",
    "year": 2026,
    "month": 5,
    "granularity": "monthly",
    "expected_evidence": 1,
    "actual_evidence": 0,
    "missing_count": 1
  }
]
```

### 9.3 Consultar status de preenchimento por período

```http
GET /views/fill-status-by-period?year=2026&period=5&business_unit_id=3
```

Resposta:
```json
[
  {
    "reporting_period_id": 12,
    "year": 2026,
    "period": 5,
    "period_type": "monthly",
    "business_unit_id": 3,
    "business_unit_name": "Fábrica Norte",
    "local_indicator_id": 7,
    "local_indicator_name": "Consumo de Energia - Fábrica Norte",
    "total_tasks": 4,
    "pending_tasks": 1,
    "completed_tasks": 3,
    "cancelled_tasks": 0,
    "fill_rate": 100.0,
    "validation_rate": 50.0
  }
]
```

### 9.4 Exemplo de DDL (PostgreSQL) para `vw_tasks_pending`

```sql
CREATE OR REPLACE VIEW vw_tasks_pending AS
SELECT
    t.id AS task_id,
    u.id AS user_id,
    u.name AS user_name,
    u.email AS user_email,
    i2.id AS local_indicator_id,
    i2.name AS local_indicator_name,
    bu.id AS business_unit_id,
    bu.name AS business_unit_name,
    rp.id AS reporting_period_id,
    rp.year,
    rp.period,
    rp.period_type,
    t.type AS task_type,
    t.status AS task_status,
    t.created_at,
    CURRENT_DATE - t.created_at::date AS days_open
FROM task t
JOIN user_local_indicator ui2 ON t.user_local_indicator_id = ui2.id
JOIN "user" u ON ui2.user_id = u.id
JOIN local_indicator i2 ON ui2.local_indicator_id = i2.id
JOIN business_unit bu ON i2.business_unit_id = bu.id
JOIN reporting_period rp ON t.reporting_period_id = rp.id
WHERE t.status NOT IN ('completed', 'cancelled');
```

> Nota: os nomes exatos das colunas e joins devem ser ajustados ao schema canônico definido em [SDD-013](./SDD-013-modelagem-tarefas-preenchimento-validacao.md) e [SDD-008](./SDD-008-modelagem-indicadores.md).

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Views iniciais de auditoria e alertas. |
| 1.1 | 2026-06-15 | Revisão intermediária da estrutura de views. |
| 1.2 | 2026-06-15 | Adicionadas views `vw_tasks_pending`, `vw_evidence_missing`, `vw_records_pending_validation`, `vw_audit_events_by_user` e `vw_fill_status_by_period`; atualizadas tabela de views, testes, critérios de aceitação e dependências com SDD-011 a SDD-018. |
