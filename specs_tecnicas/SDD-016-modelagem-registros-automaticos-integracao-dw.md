# SDD-016 — Modelagem de Registros Automáticos e Integração DW

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-016 |
| Título | Modelagem de Registros Automáticos e Integração DW |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Parte significativa dos dados operacionais de consumo já existe em Data Warehouse (DW) ou sistemas transacionais externos. Hoje, o lançamento desses valores no inventário depende de entrada manual, o que é:

- **Lento** para centenas ou milhares de registros mensais.
- **Propenso a erro** de digitação e de unidade.
- **Pouco auditável**, pois não há rastreabilidade do dado original do DW ao registro do inventário.

Além disso, sem uma fonte de dados declarada, não é possível reaplicar, versionar ou reprocessar uma importação de forma confiável.

### 1.2 Solução

Criar duas entidades:

- **`automated_data_source`**: configuração da fonte DW, contendo nome, query SQL, expressão de agendamento (`schedule`) e configurações extras (conexão, mapeamento de colunas, etc.).
- **`automated_record_import`**: registro individual importado do DW, vinculado obrigatoriamente a uma fonte e a um `EmissionRecord`, com status de importação e rastreabilidade completa.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### AutomatedDataSource (fonte DW)

- `name` é único global.
- `query` armazena a consulta SQL executada no DW.
- `schedule` é uma expressão de agendamento (ex.: cron `"0 2 1 * *"`, ou string vazia para execução manual).
- `config` é um campo estruturado (JSON/texto) com parâmetros de conexão, mapeamento de colunas e outras opções específicas da fonte.
- `is_active` é um flag inteiro 0/1; fontes inativas não são executadas automaticamente.
- `last_run_at` e `next_run_at` registram execuções e próximos agendamentos.
- `created_at` e `updated_at` são preenchidos automaticamente pelo servidor.
- Não é possível excluir uma fonte que possua registros importados (`AutomatedRecordImport`) vinculados.

#### AutomatedRecordImport (registro importado)

- Pertence obrigatoriamente a uma `AutomatedDataSource` e a um `EmissionRecord`.
- A combinação (`automated_data_source_id`, `external_id`) deve ser única, garantindo idempotência por fonte.
- `external_id` identifica o registro no DW origem (chave natural do sistema externo).
- `status` é obrigatório, podendo ser `"imported"` ou `"validated"`.
- `raw_data` armazena os dados brutos retornados pela query (JSON), para auditoria e reprocessamento.
- `mapped_data` armazena os valores já mapeados para os campos do `EmissionRecord` (JSON).
- `validation_errors` armazena erros encontrados durante a validação (JSON ou texto).
- `imported_at` e `validated_at` são preenchidos automaticamente nas transições de status.
- Registros com status `"validated"` são **imutáveis**: não podem ser editados nem excluídos pelo usuário.
- Para reprocessar um registro validado, é necessário criar uma nova importação (ou invalidar a atual via operação específica, se permitida futuramente).

### 2.2 Fluxos de Importação

#### Importação Manual (`POST /automated-data-sources/{id}/run`)

1. Executa a `query` da fonte no DW.
2. Para cada linha retornada:
   - Gera `external_id` a partir da chave natural definida no `config`.
   - Aplica o mapeamento de colunas (`mapped_data`).
   - Verifica duplicidade por (`automated_data_source_id`, `external_id`).
   - Cria ou atualiza `AutomatedRecordImport` com status `"imported"` e `raw_data` completo.
3. Retorna resumo: total processado, criados, atualizados, ignorados e erros.

#### Importação Agendada

1. O agendador consulta fontes ativas (`is_active = 1`) cuja `next_run_at` <= agora.
2. Executa o mesmo fluxo da importação manual.
3. Atualiza `last_run_at` e recalcula `next_run_at` com base no `schedule`.

#### Validação (`POST /automated-record-imports/{id}/validate`)

1. Verifica se o `mapped_data` contém campos obrigatórios (`local_indicator_id`, `year`, `month`, `input_value`, `input_unit`).
2. Resolve a conversão de unidade, se necessário.
3. Verifica se o `LocalIndicator` e a BU são compatíveis com os dados da fonte.
4. Se válido:
   - Cria ou atualiza o `EmissionRecord` vinculado.
   - Transiciona o import para `"validated"`.
   - Preenche `validated_at`.
5. Se inválido:
   - Armazena os erros em `validation_errors`.
   - Mantém status `"imported"`.

#### Reprocessamento

- Para registros `"imported"` com erros, a reexecução da fonte pode atualizar `raw_data` e `mapped_data` desde que o `external_id` permaneça o mesmo.
- Registros `"validated"` não são sobrescritos por uma nova importação; gera-se um novo `AutomatedRecordImport` com versão incremental, se previsto no `config`.

### 2.3 Integrações

- `AutomatedDataSource` é referenciada por `AutomatedRecordImport`.
- `AutomatedRecordImport` referencia `EmissionRecord`.
- `EmissionRecord` pode ser criado automaticamente durante a validação de um import.

## 3. Modelagem de Dados

### 3.1 Tabela `automated_data_source`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `name` | `String` | Sim | `UNIQUE`, não nulo | Nome descritivo da fonte DW. |
| `query` | `Text` | Sim | não nulo | Query SQL executada no DW. |
| `schedule` | `String` | Não | default="" | Expressão de agendamento (cron ou similar). |
| `config` | `JSON` / `Text` | Não | nullable | Configurações de conexão, mapeamento e extras. |
| `is_active` | `Integer` | Não | default=1 | Flag de ativo (0/1). |
| `last_run_at` | `DateTime` | Não | nullable | Data da última execução. |
| `next_run_at` | `DateTime` | Não | nullable | Data da próxima execução agendada. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Data de criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Data de atualização. |

**Constraints adicionais:**
- `UNIQUE(name)`.

**Relacionamentos:**
- `automated_record_imports` → `AutomatedRecordImport` (1:N, `RESTRICT`).

### 3.2 Tabela `automated_record_import`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `automated_data_source_id` | `Integer` | Sim | FK → `automated_data_source.id`, `RESTRICT` | Fonte de origem. |
| `emission_record_id` | `Integer` | Sim | FK → `emission_record.id`, `RESTRICT` | Registro de emissão vinculado. |
| `external_id` | `String` | Sim | não nulo | Identificador do registro no DW. |
| `status` | `String` | Sim | default="imported" | Status: imported/validated. |
| `raw_data` | `JSON` / `Text` | Não | nullable | Dados brutos retornados pela query. |
| `mapped_data` | `JSON` / `Text` | Não | nullable | Dados mapeados para o registro. |
| `validation_errors` | `JSON` / `Text` | Não | nullable | Erros de validação. |
| `imported_at` | `DateTime` | Sim | `server_default=func.now()` | Data de importação. |
| `validated_at` | `DateTime` | Não | nullable | Data de validação. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Data de criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Data de atualização. |

**Constraints adicionais:**
- `UniqueConstraint("automated_data_source_id", "external_id")`.

**Relacionamentos:**
- `automated_data_source` → `AutomatedDataSource` (N:1).
- `emission_record` → `EmissionRecord` (N:1).

### 3.3 Diagrama Conceitual

```text
+-------------------------+        +-------------------------+
| AutomatedDataSource     |<-------| AutomatedRecordImport   |
|                         |   1:N  |                         |
+-------------------------+        +-------------------------+
                                           |
                                           v
                                    +----------------+
                                    | EmissionRecord |
                                    +----------------+
```

## 4. API / Interface

### 4.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /automated-data-sources` | Lista fontes DW. Filtros: `name`, `is_active`. |
| `POST /automated-data-sources` | Cria nova fonte DW. |
| `GET /automated-data-sources/{id}` | Retorna uma fonte. |
| `PUT /automated-data-sources/{id}` | Atualiza fonte (não afeta imports validados). |
| `DELETE /automated-data-sources/{id}` | Remove fonte (bloqueado se houver imports). |
| `POST /automated-data-sources/{id}/run` | Executa importação manual. |
| `GET /automated-record-imports` | Lista imports. Filtros: `automated_data_source_id`, `emission_record_id`, `status`, `external_id`. |
| `POST /automated-record-imports` | Cria importação manualmente (uso avançado). |
| `GET /automated-record-imports/{id}` | Retorna um import. |
| `PUT /automated-record-imports/{id}` | Atualiza importação **somente** se `status = "imported"`. |
| `DELETE /automated-record-imports/{id}` | Remove importação **somente** se `status = "imported"`. |
| `POST /automated-record-imports/{id}/validate` | Valida importação e cria/atualiza `EmissionRecord`. |
| `POST /automated-record-imports/{id}/invalidate` | *(Futuro)* Reverte validação, se permitido. |

### 4.2 Schemas

- `AutomatedDataSourceBase`: `name`, `query`, `schedule` (opcional), `config` (opcional), `is_active`.
- `AutomatedRecordImportBase`: `automated_data_source_id`, `external_id`, `raw_data` (opcional), `mapped_data` (opcional).

## 5. Indicações de Testes

### 5.1 Integridade Referencial

- Excluir `AutomatedDataSource` com `AutomatedRecordImport` vinculado → 409.
- Excluir `AutomatedRecordImport` com `status = "validated"` → 409.
- Excluir `EmissionRecord` vinculado a um import validado → 409 (via `RESTRICT`).

### 5.2 Unicidade

- Fonte DW com `name` duplicado → erro.
- Import duplicado pela combinação (`automated_data_source_id`, `external_id`) → erro.

### 5.3 Imutabilidade

- `PUT` em import com `status = "validated"` → 409.
- `DELETE` em import com `status = "validated"` → 409.
- Alteração de `raw_data` ou `mapped_data` via API direta em import validado → 409.

### 5.4 Importação e Validação

- Execução de fonte retorna 0 registros → resumo vazio.
- Registro com `external_id` já existente na mesma fonte → atualiza `raw_data` e `mapped_data` se `status = "imported"`.
- Registro com `external_id` já existente e `status = "validated"` → ignora ou cria nova versão, conforme config.
- Validação com campos obrigatórios ausentes → preenche `validation_errors` e mantém `"imported"`.
- Validação bem-sucedida → cria `EmissionRecord`, vincula e muda para `"validated"`.

### 5.5 Agendamento

- Fonte inativa não é executada pelo agendador.
- Fonte com `schedule` vazio só executa via endpoint manual.
- Atualização de `last_run_at` e `next_run_at` após execução automática.

## 6. Critérios de Aceitação

- [ ] Fontes DW são cadastráveis com nome único, query e configuração de mapeamento.
- [ ] Importações manuais e agendadas criam `AutomatedRecordImport` vinculado à fonte.
- [ ] Cada import é único por fonte e `external_id`.
- [ ] Validação cria/atualiza `EmissionRecord` e transiciona o status para `"validated"`.
- [ ] Registros `"validated"` não são editáveis nem excluíveis pelo usuário.
- [ ] Dados brutos (`raw_data`) são preservados para auditoria.
- [ ] Exclusão de fonte é bloqueada enquanto houver imports vinculados.

## 7. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md)
- [SDD-002 — Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-008 — Indicadores](./SDD-008-modelagem-indicadores.md)
- [SDD-009 — Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)

## 8. Decisões de Design

- **Separação fonte/import:** a fonte DW é configurada uma vez e reaproveitada por múltiplas execuções de importação, enquanto cada `AutomatedRecordImport` representa uma linha de dados concreta.
- **`external_id` como chave natural:** garante idempotência e permite reprocessamento sem duplicar registros.
- **Status explícito `"imported"` / `"validated"`:** separa o momento de ingestão do momento de aceitação no inventário, permitindo revisão e correção antes da imutabilidade.
- **Imutabilidade após validação:** protege a rastreabilidade e a auditoria do cálculo de emissões, que depende do `EmissionRecord`.
- **`config` e campos JSON genéricos:** permitem adaptar a fonte a diferentes estruturas de DW sem alterar o schema do banco.
- **Criação do `EmissionRecord` na validação:** o registro só entra no inventário oficial após validação explícita, não automaticamente na importação.

## 9. Exemplos

### 9.1 Criação de uma fonte DW

```http
POST /automated-data-sources
Content-Type: application/json

{
  "name": "Consumo de Diesel - Frota",
  "query": "SELECT bu_code, year, month, liters, unit FROM dw.fuel_consumption WHERE fuel = 'diesel'",
  "schedule": "0 2 1 * *",
  "config": {
    "connection": "dw_readonly",
    "external_id_columns": ["bu_code", "year", "month", "fuel"],
    "column_mapping": {
      "local_indicator_id": null,
      "business_unit_code": "bu_code",
      "year": "year",
      "month": "month",
      "input_value": "liters",
      "input_unit": "unit"
    }
  },
  "is_active": 1
}
```

### 9.2 Execução manual de importação

```http
POST /automated-data-sources/3/run
```

Resposta:
```json
{
  "processed": 120,
  "created": 118,
  "updated": 2,
  "ignored": 0,
  "errors": 0
}
```

### 9.3 Validação de um import

```http
POST /automated-record-imports/42/validate
```

Resposta quando válido:
```json
{
  "id": 42,
  "status": "validated",
  "emission_record_id": 105,
  "validated_at": "2026-06-15T10:00:00"
}
```

Resposta quando inválido:
```json
{
  "id": 42,
  "status": "imported",
  "validation_errors": [
    "input_unit 'litros' não possui conversão para a unidade esperada do indicador"
  ]
}
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Criação inicial da modelagem de fontes DW e registros automáticos. |
