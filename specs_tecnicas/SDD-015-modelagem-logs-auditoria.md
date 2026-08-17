# SDD-015 — Modelagem de Logs de Auditoria

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-015 |
| Título | Modelagem de Logs de Auditoria |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O sistema processa dados sensíveis de inventário de GEE, com alterações em fatores de emissão, indicadores, registros de consumo e resultados calculados. Sem logs estruturados:

- Não é possível rastrear *quem* executou uma ação e *quando*.
- Mudanças em entidades críticas não deixam histórico de valores anteriores e novos.
- Auditorias externas e investigações de incidentes tornam-se inviáveis.
- Ações suspeitas (exclusões em massa, alteração de fatores) não podem ser detectadas.

### 1.2 Solução

Criar duas tabelas complementares de auditoria:

- **`audit_event`**: registra ações do usuário (login, criação, atualização, exclusão, cálculo, deploy, etc.).
- **`audit_trail`**: registra a mudança de estado de uma entidade específica, armazenando o estado anterior e o novo estado como dados estruturados.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### AuditEvent

- Representa uma ação atômica executada por um usuário ou processo.
- `action` é obrigatória (ex.: `create`, `update`, `delete`, `calculate`, `deploy`, `login`, `logout`).
- `entity_type` e `entity_id` são opcionais, preenchidos quando a ação está vinculada a uma entidade específica.
- `user_id` é opcional. Enquanto o sistema não possui autenticação, pode ser nulo ou conter um identificador externo.
- `ip_address` é opcional, limitado a 45 caracteres para suportar IPv6.
- `metadata` é opcional e armazena informações adicionais da ação (JSON).
- `timestamp` é preenchido automaticamente pelo servidor.
- Registros são imutáveis; não podem ser alterados ou excluídos pela API.

#### AuditTrail

- Representa a mudança de estado de uma entidade.
- `entity_type` e `entity_id` são obrigatórios.
- `action` é obrigatória e deve refletir a operação que causou a mudança (`create`, `update`, `delete`).
- `previous_state` e `new_state` armazenam o estado completo ou parcial da entidade em formato JSON.
  - Em criações, `previous_state` é nulo.
  - Em exclusões, `new_state` é nulo.
  - Em atualizações, ambos contêm o estado relevante.
- `timestamp` é preenchido automaticamente pelo servidor.
- Registros são imutáveis; não podem ser alterados ou excluídos pela API.

### 2.2 Integrações

- Operações de CRUD em entidades mestre e transacionais devem gerar `AuditEvent` e, quando aplicável, `AuditTrail`.
- O cálculo de emissões (`POST /emission-records/{id}/calculate`) deve gerar `AuditEvent` vinculado ao registro.
- Deploy e geração de indicadores devem gerar `AuditEvent` para cada operação em lote.

### 2.3 Fluxos de Erro

- Falha ao persistir auditoria não deve quebrar a operação principal; recomenda-se log assíncrono ou transação independente.
- Campos `previous_state` e `new_state` devem ser JSON válido.
- `timestamp` nulo deve ser rejeitado pelo banco via `server_default`.

## 3. Modelagem de Dados

### 3.1 Tabela `audit_event`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `user_id` | `Integer` | Não | nullable | Identificador do usuário. |
| `action` | `String` | Sim | não nulo | Nome da ação executada. |
| `entity_type` | `String` | Não | nullable | Nome da entidade afetada. |
| `entity_id` | `Integer` | Não | nullable | Identificador da entidade afetada. |
| `ip_address` | `String(45)` | Não | nullable | Endereço IP de origem. |
| `metadata` | `JSON` | Não | nullable | Dados adicionais da ação. |
| `timestamp` | `DateTime` | Sim | `server_default=func.now()` | Data/hora da ação. |

**Constraints adicionais:**
- Índice em (`timestamp`, `action`) para consultas de auditoria.
- Índice em (`entity_type`, `entity_id`) para rastreamento por entidade.

**Relacionamentos:**
- Nenhuma FK obrigatória; `user_id` e `entity_id` são referências lógicas.

### 3.2 Tabela `audit_trail`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `user_id` | `Integer` | Não | nullable | Identificador do usuário que causou a mudança. |
| `action` | `String` | Sim | não nulo | Tipo de mudança (`create`, `update`, `delete`). |
| `entity_type` | `String` | Sim | não nulo | Nome da entidade alterada. |
| `entity_id` | `Integer` | Sim | não nulo | Identificador da entidade alterada. |
| `previous_state` | `JSON` | Não | nullable | Estado anterior da entidade. |
| `new_state` | `JSON` | Não | nullable | Novo estado da entidade. |
| `ip_address` | `String(45)` | Não | nullable | Endereço IP de origem. |
| `timestamp` | `DateTime` | Sim | `server_default=func.now()` | Data/hora da mudança. |

**Constraints adicionais:**
- Índice em (`entity_type`, `entity_id`, `timestamp`) para histórico ordenado.
- Índice em (`timestamp`, `action`) para consultas temporais.

**Relacionamentos:**
- Nenhuma FK obrigatória; `user_id` e `entity_id` são referências lógicas.

### 3.3 Diagrama Conceitual

```text
+----------------+     +----------------+
|  AuditEvent    |     |  AuditTrail    |
| (ação usuário) |     | (mudança estado|
+----------------+     |  de entidade)  |
| user_id        |     +----------------+
| action         |     | user_id        |
| entity_type    |     | action         |
| entity_id      |     | entity_type    |
| ip_address     |     | entity_id      |
| metadata       |     | previous_state |
| timestamp      |     | new_state      |
+----------------+     | ip_address     |
                       | timestamp      |
                       +----------------+
```

## 4. API / Interface

- Endpoints de leitura: `/audit-events`, `/audit-trails`.
- Não há endpoints de criação, atualização ou exclusão direta; os registros são gerados internamente pelos serviços de negócio.
- `GET /audit-events` aceita filtros por `user_id`, `action`, `entity_type`, `entity_id`, `timestamp_from`, `timestamp_to`.
- `GET /audit-trails` aceita filtros por `user_id`, `action`, `entity_type`, `entity_id`, `timestamp_from`, `timestamp_to`.
- Paginação obrigatória em ambos os endpoints (padrão: 50 registros por página).

### 4.1 Schemas

- `AuditEventBase`: `user_id` (opcional), `action`, `entity_type` (opcional), `entity_id` (opcional), `ip_address` (opcional), `metadata` (opcional).
- `AuditTrailBase`: `user_id` (opcional), `action`, `entity_type`, `entity_id`, `previous_state` (opcional), `new_state` (opcional), `ip_address` (opcional).

## 5. Indicações de Testes

### 5.1 Integridade e Imutabilidade

- Inserção direta de `AuditEvent` e `AuditTrail` funciona via serviço interno.
- Tentativa de alterar um registro de auditoria → 405 ou bloqueio de negócio.
- Tentativa de excluir um registro de auditoria → 405 ou bloqueio de negócio.

### 5.2 Rastreabilidade

- Criar uma entidade gera `AuditEvent` e `AuditTrail` com `action = create`.
- Atualizar uma entidade gera `AuditTrail` com `previous_state` e `new_state` preenchidos.
- Excluir uma entidade gera `AuditTrail` com `new_state = null`.
- Calcular emissões gera `AuditEvent` vinculado ao `emission_record`.

### 5.3 Filtros e Paginação

- Filtro por `entity_type` + `entity_id` retorna apenas histórico da entidade.
- Filtro por intervalo de `timestamp` retorna apenas registros no período.
- Paginação retorna o número correto de itens por página.

### 5.4 Edge Cases

- `user_id` nulo não quebra a inserção.
- `ip_address` IPv6 longo (até 45 caracteres) é aceito.
- `metadata` com JSON grande ou aninhado é persistido sem truncamento.
- Falha ao gravar auditoria não impede a operação principal (modo de falha graceful).

## 6. Critérios de Aceitação

- [ ] Tabelas `audit_event` e `audit_trail` estão criadas no banco.
- [ ] Cada ação crítica do usuário gera um `AuditEvent`.
- [ ] Cada mudança de estado em entidade gera um `AuditTrail`.
- [ ] Estados anterior e novo são armazenados como JSON.
- [ ] Registros de auditoria são imutáveis.
- [ ] É possível consultar auditoria por entidade, ação e período.
- [ ] Paginação funciona em consultas grandes.

## 7. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md)
- [SDD-001 a SDD-009](./SDD-009-modelagem-registros-resultados.md) — entidades cujas operações serão auditadas.
- [SDD-010 — Views de Auditoria](./SDD-010-modelagem-views-auditoria.md) — views podem consumir `audit_event` e `audit_trail`.

## 8. Decisões de Design

- **Duas tabelas separadas:** `audit_event` foca em ações do usuário (alto volume, baixa granularidade); `audit_trail` foca em mudanças de estado (dados completos da entidade).
- **`user_id` opcional:** o sistema atual não possui autenticação; a coluna permite evolução futura sem migração.
- **`entity_id` como referência lógica:** uma única coluna genérica evita dezenas de FKs e permite auditar qualquer entidade.
- **JSON para estados:** flexibilidade para armazenar snapshots parciais ou completos sem alterar schema.
- **Imutabilidade:** registros de auditoria não podem ser editados ou removidos, garantindo integridade do histórico.
- **Falha graceful:** falhas na gravação de auditoria não devem abortar a operação principal.

## 9. Exemplos

### 9.1 Evento de criação de indicador

```json
{
  "id": 1,
  "user_id": null,
  "action": "create",
  "entity_type": "global_indicator",
  "entity_id": 42,
  "ip_address": "192.168.1.10",
  "metadata": { "source": "web" },
  "timestamp": "2026-06-15T14:30:00Z"
}
```

### 9.2 Trail de atualização de fator de emissão

```json
{
  "id": 1,
  "user_id": null,
  "action": "update",
  "entity_type": "emission_factor",
  "entity_id": 7,
  "previous_state": { "value": 0.5, "year": 2024 },
  "new_state": { "value": 0.55, "year": 2024 },
  "ip_address": "192.168.1.10",
  "timestamp": "2026-06-15T14:35:00Z"
}
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Modelagem inicial de `audit_event` e `audit_trail`. |
