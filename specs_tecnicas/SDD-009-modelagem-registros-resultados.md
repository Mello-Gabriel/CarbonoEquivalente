# SDD-009 — Modelagem de Registros de Consumo e Resultados de Emissão

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-009 |
| Título | Modelagem de Registros de Consumo e Resultados de Emissão |
| Versão | 1.2 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Os registros de consumo (`EmissionRecord`) são a base do cálculo de emissões do inventário de GEE. Na modelagem anterior:

- Não havia workflow explícito: o campo `status` aceitava apenas valores genéricos (`draft`, `calculated`) e não representava o ciclo de preenchimento, validação e rejeição.
- Não era possível saber *quem* submeteu, *quem* validou ou *quem* rejeitou um registro, nem o motivo da rejeição.
- O cálculo podia ser executado a qualquer momento, inclusive sobre dados ainda não validados, gerando resultados sem garantia de revisão.
- Não havia distinção entre lançamento manual e importação automática (DW/integrações).
- O registro não era vinculado formalmente a um período de reporte (`reporting_period`), a evidências (`evidence`) nem a eventos de auditoria (`audit_event`), dificultando rastreabilidade e fechamento.

### 1.2 Solução

Evoluir as tabelas `emission_record` e `emission_result` com:

- **Workflow estruturado**: status `draft`, `filled`, `validated`, `rejected` e `imported`.
- **Fonte do dado**: `source_type` (`manual` ou `automated`) para distinguir lançamentos da interface de importações.
- **Campos de auditoria de workflow**: `submitted_at`/`submitted_by`, `validated_at`/`validated_by`, `rejected_at`/`rejected_by` e `rejection_reason`.
- **Vínculo com `reporting_period`**: cada registro referencia o período de reporte ao qual pertence.
- **Rastreabilidade**: geração de `AuditEvent` e `AuditTrail` nas transições de workflow e no cálculo.
- **Cálculo controlado**: o endpoint `POST /emission-records/{id}/calculate` só pode ser executado quando o status for `validated`.
- **Integração com evidências**: um `EmissionRecord` pode possuir múltiplas evidências anexadas (conforme [SDD-014](./SDD-014-modelagem-evidencias.md)).

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### EmissionRecord

- `reporting_period_id` é obrigatório e referencia `reporting_period.id`.
- `local_indicator_id`, `year`, `month`, `input_value`, `input_unit`, `corrected_value`, `corrected_unit` e `ar_version` mantêm o comportamento anterior.
- `status` é obrigatório e aceita apenas: `"draft"`, `"filled"`, `"validated"`, `"calculated"`, `"rejected"` ou `"imported"` (conjunto canônico — ver [SDD-000 §7.6](./SDD-000-introducao.md)).
- O cálculo de emissões (SDD-111) ocorre sobre um registro `"validated"` e o transiciona para `"calculated"`; recalcular mantém `"calculated"`. `"validated"` e `"calculated"` são estados aprovados para o inventário.
- `source_type` é obrigatório e aceita apenas: `"manual"` ou `"automated"`.
  - Registros criados pela interface ou API direta usam `"manual"`.
  - Registros criados por importação em lote, DW ou integrações usam `"automated"`.
- `submitted_at` e `submitted_by` são preenchidos na transição `draft → filled`.
- `validated_at` e `validated_by` são preenchidos na transição `filled → validated`.
- `rejected_at`, `rejected_by` e `rejection_reason` são preenchidos na transição `filled → rejected` ou `validated → rejected`.
- Ao reabrir um registro `rejected` para correção, o status retorna para `draft` e os campos de submissão/validação/rejeição são limpos (ou preservados em `AuditTrail`).
- O cálculo de emissões só é permitido quando `status = "validated"`.
- Registros `imported` iniciam diretamente em `imported` e podem ser validados manualmente (`imported → validated`) ou retornados para `draft` se necessário.
- `created_at` e `updated_at` são preenchidos automaticamente pelo servidor.
- A unicidade continua sendo (`local_indicator_id`, `year`, `month`) para evitar duplicidade de lançamento por indicador e período.

#### EmissionResult

- Mantém a estrutura anterior: fator de emissão, gás, GWP, valores calculados e `calculated_at`.
- É recriado a cada cálculo bem-sucedido (limpa resultados anteriores e insere novos).
- A unicidade é (`emission_record_id`, `gas_id`).

### 2.2 Transições de Status

| De / Para | `draft` | `filled` | `validated` | `calculated` | `rejected` | `imported` |
|-----------|---------|----------|-------------|--------------|------------|------------|
| `draft` | — | Sim | Não | Não | Não | Não |
| `filled` | Sim* | — | Sim | Não | Sim | Não |
| `validated` | Não | Não | — | Sim | Sim | Não |
| `calculated` | Não | Não | Sim*** | Sim*** | Sim | Não |
| `rejected` | Sim** | Não | Não | Não | — | Não |
| `imported` | Sim** | Não | Sim | Não | Não | — |

- `*` Retorno para `draft` limpa `submitted_at`/`submitted_by` (snapshot fica em `AuditTrail`).
- `**` Retorno para `draft` ou reprocessamento a partir de `imported` limpa campos de validação/rejeição.
- `***` Recalcular um registro `calculated` o mantém em `calculated`; reabrir para correção volta a `validated` (apaga resultados) ou a `rejected`.
- `validated` é o único status a partir do qual o cálculo pode ser executado; o cálculo o transiciona para `calculated`.
- `imported → validated` é o fluxo normal de validação de dados importados.

### 2.3 Fluxos Principais

#### Criação manual

1. O usuário informa `local_indicator_id`, `reporting_period_id`, `year`, `month`, `input_value`, `input_unit` e `ar_version`.
2. O sistema converte a unidade de entrada para a unidade esperada do indicador/fator de emissão.
3. O registro é criado com `status = "draft"` e `source_type = "manual"`.
4. É gerado `AuditEvent` (`action = "create"`, `entity_type = "emission_record"`).

#### Submissão (`POST /emission-records/{id}/submit`)

1. Verifica se o status atual é `draft`.
2. Atualiza `status = "filled"`, `submitted_at = now()`, `submitted_by = user_id`.
3. Gera `AuditEvent` e `AuditTrail` da transição.
4. Notifica validadores responsáveis (conforme [SDD-018](./SDD-018-modelagem-notificacoes-email.md)).

#### Validação (`POST /emission-records/{id}/validate`)

1. Verifica se o status atual é `filled` ou `imported`.
2. Atualiza `status = "validated"`, `validated_at = now()`, `validated_by = user_id`.
3. Limpa `rejected_at`, `rejected_by`, `rejection_reason`.
4. Gera `AuditEvent` e `AuditTrail`.
5. Permite execução do cálculo.

#### Rejeição (`POST /emission-records/{id}/reject`)

1. Verifica se o status atual é `filled` ou `validated`.
2. Recebe `rejection_reason` obrigatório.
3. Atualiza `status = "rejected"`, `rejected_at = now()`, `rejected_by = user_id`, `rejection_reason`.
4. Limpa `validated_at`, `validated_by`.
5. Gera `AuditEvent` e `AuditTrail`.
6. Notifica o preenchedor responsável para correção.

#### Cálculo (`POST /emission-records/{id}/calculate`)

1. Verifica se `status = "validated"`; caso contrário, retorna 409.
2. Busca o fator de emissão via `LocalIndicatorEmissionFactor`.
3. Para cada gás, calcula emissão e CO₂e usando GWP.
4. Limpa e recria os `EmissionResult`.
5. Gera `AuditEvent` (`action = "calculate"`).

#### Importação automatizada

1. Registros são criados com `status = "imported"` e `source_type = "automated"`.
2. Opcionalmente vinculam evidências do arquivo de origem.
3. Devem passar por validação manual antes do cálculo.

### 2.4 Fluxos de Erro

- Tentar calcular com `status != "validated"` → 409 com detalhe "Registro deve estar validado antes do cálculo".
- Tentar validar sem `filled`/`imported` → 409.
- Tentar rejeitar sem `filled`/`validated` → 409.
- Tentar submeter sem `draft` → 409.
- `rejection_reason` ausente na rejeição → 422.
- `source_type` inválido → 422.
- `status` inválido → 422.
- Período de reporte `closed` ou `locked` (conforme [SDD-017](./SDD-017-modelagem-periodos-fechamento-anual.md)) → 409 para criação/edição/exclusão.

## 3. Modelagem de Dados

### 3.1 Tabela `emission_record`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `reporting_period_id` | `Integer` | Sim | FK → `reporting_period.id`, `RESTRICT` | Período de reporte vinculado. |
| `local_indicator_id` | `Integer` | Sim | FK → `local_indicator.id`, `RESTRICT` | Instância operacional do indicador. |
| `year` | `Integer` | Sim | não nulo | Ano de referência. |
| `month` | `Integer` | Sim | não nulo | Mês de referência (1–12). |
| `input_value` | `Float` | Sim | não nulo | Valor informado pelo usuário. |
| `input_unit` | `String` | Sim | não nulo | Unidade do valor informado. |
| `corrected_value` | `Float` | Sim | não nulo | Valor convertido para a unidade do fator de emissão. |
| `corrected_unit` | `String` | Sim | não nulo | Unidade após conversão. |
| `unit_conversion_id` | `Integer` | Não | FK → `unit_conversion.id`, `SET NULL` | Conversão aplicada. |
| `ar_version` | `String` | Sim | default="AR5" | Versão do AR de GWP. |
| `status` | `String` | Sim | default="draft" | Status do workflow. |
| `source_type` | `String` | Sim | default="manual" | Origem do registro. |
| `submitted_at` | `DateTime` | Não | nullable | Data/hora de submissão. |
| `submitted_by` | `Integer` | Não | FK → `user.id`, `SET NULL` | Usuário que submeteu. |
| `validated_at` | `DateTime` | Não | nullable | Data/hora de validação. |
| `validated_by` | `Integer` | Não | FK → `user.id`, `SET NULL` | Usuário que validou. |
| `rejected_at` | `DateTime` | Não | nullable | Data/hora de rejeição. |
| `rejected_by` | `Integer` | Não | FK → `user.id`, `SET NULL` | Usuário que rejeitou. |
| `rejection_reason` | `String` | Não | nullable | Motivo da rejeição. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Data de criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Data de atualização. |

**Constraints adicionais:**
- `UniqueConstraint("local_indicator_id", "year", "month")`.
- Check constraint: `status IN ('draft', 'filled', 'validated', 'calculated', 'rejected', 'imported')`.
- Check constraint: `source_type IN ('manual', 'automated')`.
- Check constraint: `month BETWEEN 1 AND 12`.
- Check constraint: se `status = 'filled'`, `submitted_at` e `submitted_by` devem estar preenchidos (recomenda-se validação na API).
- Check constraint: se `status = 'validated'`, `validated_at` e `validated_by` devem estar preenchidos.
- Check constraint: se `status = 'rejected'`, `rejected_at`, `rejected_by` e `rejection_reason` devem estar preenchidos.

**Relacionamentos:**
- `reporting_period` → `ReportingPeriod` (N:1).
- `local_indicator` → `LocalIndicator` (N:1).
- `unit_conversion` → `UnitConversion` (N:1).
- `submitted_by_user` → `User` (N:1).
- `validated_by_user` → `User` (N:1).
- `rejected_by_user` → `User` (N:1).
- `emission_results` → `EmissionResult` (1:N, `CASCADE`).
- `evidences` → `Evidence` (1:N, `RESTRICT`, conforme [SDD-014](./SDD-014-modelagem-evidencias.md)).

### 3.2 Tabela `emission_result`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `emission_record_id` | `Integer` | Sim | FK → `emission_record.id`, `CASCADE` | Registro de emissão. |
| `emission_factor_id` | `Integer` | Sim | FK → `emission_factor.id`, `RESTRICT` | Fator de emissão aplicado. |
| `gas_id` | `Integer` | Sim | FK → `gas_definition.id`, `RESTRICT` | Gás. |
| `ar_version` | `String` | Sim | não nulo | Versão do AR. |
| `fe_value` | `Float` | Sim | não nulo | Valor do fator de emissão. |
| `gas_emission` | `Float` | Sim | não nulo | Emissão do gás. |
| `gwp_value` | `Float` | Sim | não nulo | Valor do GWP aplicado. |
| `co2eq_emission` | `Float` | Sim | não nulo | Emissão em CO₂e. |
| `calculated_at` | `DateTime` | Sim | `server_default=func.now()` | Data/hora do cálculo. |

**Constraints adicionais:**
- `UniqueConstraint("emission_record_id", "gas_id")`.

**Relacionamentos:**
- `emission_record` → `EmissionRecord` (N:1).
- `emission_factor` → `EmissionFactor` (N:1).
- `gas` → `GasDefinition` (N:1).

### 3.3 Diagrama Conceitual

```text
+----------------+       +------------------+       +----------------+
| ReportingPeriod|<----->| EmissionRecord   |<----->| LocalIndicator     |
+----------------+  1:N   +------------------+  N:1  +----------------+
                                |   |   |
                +---------------+   |   +---------------+
                |                   |                   |
                v                   v                   v
        +---------------+   +---------------+   +------------+
        | EmissionResult|   | Evidence      |   | User       |
        +---------------+   +---------------+   +------------+
                |
                v
        +---------------+
        | AuditEvent    |
        +---------------+
```

> `AuditEvent` e `AuditTrail` (conforme [SDD-015](./SDD-015-modelagem-logs-auditoria.md)) registram transições de workflow e cálculo de forma lógica, sem FK obrigatória no banco.

## 4. API / Interface

### 4.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /emission-records` | Lista registros. Filtros: `local_indicator_id`, `reporting_period_id`, `year`, `month`, `status`, `source_type`, `submitted_by`, `validated_by`. |
| `GET /emission-records/{id}` | Retorna um registro com resultados e evidências. |
| `POST /emission-records` | Cria um novo registro manual (`status = "draft"`, `source_type = "manual"`). |
| `PUT /emission-records/{id}` | Atualiza dados de entrada. Permitido apenas em `draft` ou `rejected` (que retorna para `draft`). |
| `DELETE /emission-records/{id}` | Remove o registro se não houver resultados e o período estiver aberto. |
| `POST /emission-records/{id}/submit` | Transiciona `draft → filled`. |
| `POST /emission-records/{id}/validate` | Transiciona `filled`/`imported → validated`. |
| `POST /emission-records/{id}/reject` | Transiciona `filled`/`validated → rejected`. Requer `rejection_reason`. |
| `POST /emission-records/{id}/calculate` | Executa o cálculo de emissões. Requer `status = "validated"`. |
| `GET /emission-results` | Lista resultados. Filtros: `emission_record_id`, `gas_id`, `ar_version`. |
| `GET /emission-results/{id}` | Retorna um resultado. |
| `POST /emission-records/import` | Cria registros em lote com `source_type = "automated"` e `status = "imported"` (conforme [SDD-016](./SDD-016-modelagem-registros-automaticos-integracao-dw.md)). |

### 4.2 Schemas

- `EmissionRecordBase`: `reporting_period_id`, `local_indicator_id`, `year`, `month`, `input_value`, `input_unit`, `ar_version` (opcional, default="AR5").
- `EmissionRecordCreate` (manual): estende `EmissionRecordBase` com `source_type = "manual"` e `status = "draft"`.
- `EmissionRecordUpdate`: `input_value`, `input_unit`, `ar_version`. Não permite alterar `local_indicator_id`, `year`, `month`, `reporting_period_id` nem `source_type`.
- `EmissionRecordResponse`: estende `EmissionRecordBase` com `id`, `corrected_value`, `corrected_unit`, `unit_conversion_id`, `status`, `source_type`, `submitted_at`, `submitted_by`, `validated_at`, `validated_by`, `rejected_at`, `rejected_by`, `rejection_reason`, `created_at`, `updated_at`, `emission_results`, `evidences`.
- `EmissionRecordSubmit`: sem body ou com `submitted_by` opcional (preenchido pelo token).
- `EmissionRecordValidate`: sem body ou com `validated_by` opcional.
- `EmissionRecordReject`: `rejection_reason` obrigatório, `rejected_by` opcional.
- `EmissionResultResponse`: `id`, `emission_record_id`, `emission_factor_id`, `gas_id`, `ar_version`, `fe_value`, `gas_emission`, `gwp_value`, `co2eq_emission`, `calculated_at`.

## 5. Indicações de Testes

### 5.1 Workflow

- Criar registro manual → `status = "draft"`, `source_type = "manual"`.
- Submeter → `status = "filled"`, `submitted_at` e `submitted_by` preenchidos.
- Validar → `status = "validated"`, `validated_at` e `validated_by` preenchidos.
- Rejeitar → `status = "rejected"`, `rejected_at`, `rejected_by`, `rejection_reason` preenchidos; `validated_at` limpo.
- Reabrir rejeitado → retorna para `draft` e limpa campos de submissão/validação/rejeição (preservando histórico em `AuditTrail`).
- Importar → `status = "imported"`, `source_type = "automated"`.
- Transições inválidas (`draft → validated`, `validated → filled`, etc.) → 409.

### 5.2 Cálculo

- Calcular registro `validated` → sucesso, resultados criados, `AuditEvent` gerado.
- Calcular registro `draft`, `filled`, `rejected` ou `imported` → 409.
- Calcular registro `validated` sem fator de emissão associado → 422.
- Recalcular registro `validated` → apaga resultados anteriores e recria.

### 5.3 Integridade Referencial

- Excluir `LocalIndicator` com `EmissionRecord` vinculado → 409.
- Excluir `ReportingPeriod` com `EmissionRecord` vinculado → 409.
- Excluir `UnitConversion` com `EmissionRecord` vinculado → `SET NULL`.
- Excluir `EmissionRecord` com resultados → opção de bloqueio ou cascata (recomenda-se bloqueio ou exclusão explícita dos resultados).
- Excluir `EmissionRecord` com evidências vinculadas → 409 (conforme [SDD-014](./SDD-014-modelagem-evidencias.md)).

### 5.4 Auditoria

- Cada transição de workflow gera `AuditEvent` e `AuditTrail`.
- Cálculo gera `AuditEvent` com `action = "calculate"` e `entity_type = "emission_record"`.
- Criação/atualização/exclusão geram `AuditEvent`/`AuditTrail` correspondentes.

### 5.5 Bloqueio por Período

- Criar/editar/excluir `EmissionRecord` em `ReportingPeriod` `"open"` → sucesso.
- Criar/editar/excluir `EmissionRecord` em `ReportingPeriod` `"closed"` ou `"locked"` → 409.

## 6. Critérios de Aceitação

- [ ] Tabelas `emission_record` e `emission_result` criadas com a estrutura atualizada.
- [ ] `EmissionRecord` possui `reporting_period_id`, `status`, `source_type` e campos de submissão/validação/rejeição.
- [ ] Workflow respeita as transições permitidas.
- [ ] Cálculo só é executado quando `status = "validated"`.
- [ ] Importações criam registros com `source_type = "automated"` e `status = "imported"`.
- [ ] Cada transição de workflow gera `AuditEvent` e `AuditTrail`.
- [ ] Evidências podem ser anexadas a um `EmissionRecord`.
- [ ] Períodos `closed`/`locked` bloqueiam alterações em `EmissionRecord`.
- [ ] Usuários sem permissão de validação/rejeição recebem 403 nos endpoints correspondentes.
- [ ] Notificações são enviadas aos responsáveis em submissão e rejeição.

## 7. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md).
- [SDD-005 — Conversões de Unidade](./SDD-005-modelagem-conversoes-unidade.md) (tabela `unit_conversion`).
- [SDD-006 — Gases e GWP](./SDD-006-modelagem-gases-gwp.md) (tabelas `gas_definition` e `gwp`).
- [SDD-007 — Fatores de Emissão](./SDD-007-modelagem-fatores-emissao.md) (tabelas `emission_factor` e `emission_factor_gas`).
- [SDD-008 — Indicadores](./SDD-008-modelagem-indicadores.md) (tabelas `global_indicator`, `local_indicator` e `local_indicator_emission_factor`).
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md) (tabela `user` e permissões de workflow).
- [SDD-012 — Associações de Usuário, BU e LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md) (controle de quem preenche/valida).
- [SDD-013 — Tarefas de Preenchimento e Validação](./SDD-013-modelagem-tarefas-preenchimento-validacao.md) (tarefas derivadas das transições de workflow).
- [SDD-014 — Evidências](./SDD-014-modelagem-evidencias.md) (anexos a `EmissionRecord`).
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md) (`audit_event` e `audit_trail`).
- [SDD-017 — Períodos e Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md) (tabela `reporting_period` e regras de fechamento).
- [SDD-018 — Notificações por E-mail](./SDD-018-modelagem-notificacoes-email.md) (notificações de submissão/rejeição).
- [SDD-016 — Registros Automáticos e Integração com DW](./SDD-016-modelagem-registros-automaticos-integracao-dw.md) (importação `automated`).

## 8. Decisões de Design

- **Status como string com check constraint:** mantém compatibilidade com o sistema atual e permite evolução futura para enum.
- **`source_type` explícito:** distingue lançamentos manuais de importações, permitindo regras e relatórios diferenciados.
- **Cálculo apenas após `validated`:** garante que resultados sejam produzidos apenas sobre dados revisados, reduzindo retrabalho e erros.
- **Campos de auditoria diretamente na tabela:** em vez de depender exclusivamente de `AuditTrail`, os campos `submitted_by`, `validated_by`, `rejected_by` etc. permitem consultas rápidas de status sem joins complexos.
- **FKs para `user.id` com `SET NULL`:** preserva o registro mesmo que o usuário seja inativado ou removido (o histórico permanece em `AuditTrail`).
- **`reporting_period_id` obrigatório:** formaliza o vínculo com o ciclo de reporte e permite bloqueios por fechamento de forma simples.
- **Rejeição mantém `rejection_reason` obrigatório:** força documentação do motivo, melhorando a comunicação entre preenchedores e validadores.
- **Resultados recriados a cada cálculo:** simplifica a lógica e garante consistência com os dados atuais do registro.
- **Auditoria em transação separada (graceful failure):** falhas na gravação de `AuditEvent`/`AuditTrail` não devem abortar a operação principal.

## 9. Exemplos

### 9.1 Criar registro manual

```http
POST /emission-records
Content-Type: application/json

{
  "reporting_period_id": 7,
  "local_indicator_id": 42,
  "year": 2025,
  "month": 3,
  "input_value": 1500.0,
  "input_unit": "kg",
  "ar_version": "AR5"
}
```

Resposta:
```json
{
  "id": 123,
  "reporting_period_id": 7,
  "local_indicator_id": 42,
  "year": 2025,
  "month": 3,
  "input_value": 1500.0,
  "input_unit": "kg",
  "corrected_value": 1.5,
  "corrected_unit": "t",
  "unit_conversion_id": 5,
  "ar_version": "AR5",
  "status": "draft",
  "source_type": "manual",
  "submitted_at": null,
  "submitted_by": null,
  "validated_at": null,
  "validated_by": null,
  "rejected_at": null,
  "rejected_by": null,
  "rejection_reason": null,
  "created_at": "2026-06-15T10:00:00Z",
  "updated_at": "2026-06-15T10:00:00Z"
}
```

### 9.2 Submeter para validação

```http
POST /emission-records/123/submit
```

Resposta:
```json
{
  "id": 123,
  "status": "filled",
  "submitted_at": "2026-06-15T10:05:00Z",
  "submitted_by": 8
}
```

### 9.3 Validar e calcular

```http
POST /emission-records/123/validate
```

```http
POST /emission-records/123/calculate
```

Resposta:
```json
{
  "status": "calculated",
  "results_count": 3
}
```

### 9.4 Rejeitar registro

```http
POST /emission-records/123/reject
Content-Type: application/json

{
  "rejection_reason": "Valor de consumo inconsistente com fatura de energia."
}
```

Resposta:
```json
{
  "id": 123,
  "status": "rejected",
  "rejected_at": "2026-06-15T10:30:00Z",
  "rejected_by": 9,
  "rejection_reason": "Valor de consumo inconsistente com fatura de energia."
}
```

### 9.5 Importação automatizada

```http
POST /emission-records/import
Content-Type: application/json

{
  "records": [
    {
      "reporting_period_id": 7,
      "local_indicator_id": 42,
      "year": 2025,
      "month": 3,
      "input_value": 1600.0,
      "input_unit": "kg",
      "ar_version": "AR5"
    }
  ]
}
```

Resposta:
```json
{
  "created": 1,
  "status": "imported",
  "source_type": "automated"
}
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Modelagem inicial das tabelas `emission_record` e `emission_result`. |
| 1.2 | 2026-06-15 | Adição de workflow (`status`, `source_type`), campos de auditoria de submissão/validação/rejeição, vínculo com `reporting_period`, integração com `evidence`, `audit_event` e regra de cálculo apenas após `validated`. |
