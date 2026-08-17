# SDD-121 — RF: Registros Automáticos (DW/BigQuery)

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-121 |
| Título | RF: Registros Automáticos (DW/BigQuery) |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Grande parte dos dados operacionais de consumo já está disponível em Data Warehouse (DW) corporativo ou no BigQuery, mas ainda precisa ser replicada manualmente no inventário de GEE. Essa abordagem é:

- **Lenta** quando são centenas ou milhares de registros mensais.
- **Propensa a erro** de digitação, unidade e alocação de indicador.
- **Pouco auditável**, pois não há rastreabilidade entre o dado de origem no DW e o registro do inventário.
- **Insegura**, porque registros de origem automática podem ser editados livremente, perdendo a confiança no cálculo de emissões.

Além disso, sem uma validação obrigatória, dados inconsistentes do DW podem contaminar os registros oficiais de emissão.

### 1.2 Solução

Oferecer um módulo de registros automáticos que permita:

1. Configurar fontes DW/BigQuery com query, agendamento e mapeamento de colunas.
2. Executar importações manuais ou agendadas de forma idempotente.
3. Revisar e validar cada registro importado antes de incorporá-lo ao inventário.
4. Tornar os registros automáticos **imutáveis** após a validação.

## 2. Comportamento Esperado

### 2.1 Funcionalidades

#### Configuração de Fontes DW

- CRUD de fontes de dados automáticas (`AutomatedDataSource`).
- Cada fonte possui nome único, query SQL, expressão de agendamento e configuração de mapeamento.
- Fontes podem ser ativadas ou inativadas.
- A exclusão de uma fonte só é permitida se não houver registros importados vinculados.

#### Importação e Sincronização

- Execução manual por endpoint ou botão na interface.
- Execução agendada periódica para fontes ativas com `schedule` preenchido.
- Cada linha retornada pela query gera ou atualiza um `AutomatedRecordImport`.
- A chave de idempotência é a combinação (`automated_data_source_id`, `external_id`).
- Dados brutos (`raw_data`) e dados mapeados (`mapped_data`) são preservados para auditoria.

#### Validação Obrigatória

- Nenhum registro importado entra no inventário como `EmissionRecord` sem passar pela validação.
- A validação verifica campos obrigatórios, conversão de unidade, compatibilidade de `LocalIndicator` e BU.
- Registros inválidos permanecem em status `"imported"` com os erros registrados em `validation_errors`.
- Registros válidos são vinculados a um `EmissionRecord` e transicionam para `"validated"`.

#### Imutabilidade após Validação

- Registros com status `"validated"` não podem ser editados nem excluídos pelo usuário.
- O `EmissionRecord` vinculado passa a seguir as regras de fechamento de período ([SDD-017](./SDD-017-modelagem-periodos-fechamento-anual.md)).
- Reprocessamento só é possível criando uma nova importação ou invalidando a atual via operação futura.

### 2.2 Regras de Negócio

#### AutomatedDataSource

- `name` é único global.
- `query` deve ser uma consulta SQL válida para o DW/BigQuery configurado.
- `schedule` segue sintaxe cron ou fica vazio para execução somente manual.
- `config` define conexão, mapeamento de colunas, chave natural (`external_id`) e outras opções.
- `is_active` igual a `0` impede execução automática, mas não bloqueia execução manual.
- `last_run_at` e `next_run_at` são atualizados automaticamente.

#### AutomatedRecordImport

- Pertence obrigatoriamente a uma fonte e a um `EmissionRecord` (criado durante a validação).
- `external_id` identifica o registro no sistema externo.
- `status` obrigatório: `"imported"` ou `"validated"`.
- `raw_data` e `mapped_data` são preservados para auditoria.
- `validation_errors` é preenchido quando a validação falha.
- `imported_at` e `validated_at` são preenchidos automaticamente.
- Registros `"validated"` são imutáveis.

### 2.3 Fluxos Principais

#### Configurar nova fonte DW

1. Usuário acessa a tela de fontes automáticas.
2. Preenche nome, query SQL, agendamento e configuração de mapeamento.
3. Sistema valida nome único e sintaxe básica.
4. Fonte é criada com `is_active = 1`.

#### Executar importação manual

1. Usuário seleciona uma fonte e aciona "Executar importação".
2. Sistema executa a query no DW/BigQuery.
3. Para cada linha:
   - Gera `external_id` a partir da chave natural configurada.
   - Aplica o mapeamento de colunas.
   - Cria ou atualiza `AutomatedRecordImport` com status `"imported"`.
4. Sistema retorna resumo da execução.

#### Importação agendada

1. Agendador identifica fontes ativas com `next_run_at` <= agora.
2. Executa o mesmo fluxo da importação manual.
3. Atualiza `last_run_at` e recalcula `next_run_at`.

#### Validar registro importado

1. Usuário acessa a lista de registros importados.
2. Seleciona um ou mais registros e aciona "Validar".
3. Sistema verifica campos obrigatórios, unidade e indicador.
4. Se válido:
   - Cria ou atualiza `EmissionRecord`.
   - Transiciona o import para `"validated"`.
   - Preenche `validated_at`.
5. Se inválido:
   - Armazena erros em `validation_errors`.
   - Mantém status `"imported"`.

### 2.4 Fluxos Alternativos

#### Reprocessamento de registro com erro

1. Usuário reexecuta a fonte.
2. Se o `external_id` já existe e status é `"imported"`, o sistema atualiza `raw_data` e `mapped_data`.
3. Se o status é `"validated"`, o sistema ignora ou cria nova versão conforme configuração da fonte.

#### Inativar fonte

1. Usuário edita a fonte e define `is_active = 0`.
2. Importações agendadas são suspensas.
3. Execuções manuais ainda são permitidas.

### 2.5 Fluxos de Erro

- Tentar criar fonte com `name` duplicado → erro 422.
- Tentar excluir fonte com imports vinculados → erro 409.
- Tentar editar ou excluir import `"validated"` → erro 409.
- Validação com campos obrigatórios ausentes → mantém `"imported"` e registra erros.
- Query da fonte falhar → execução retorna erro e não altera imports existentes.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /automated-data-sources` | Lista fontes DW. Filtros: `name`, `is_active`. |
| `POST /automated-data-sources` | Cria nova fonte DW. |
| `GET /automated-data-sources/{id}` | Retorna uma fonte. |
| `PUT /automated-data-sources/{id}` | Atualiza fonte. Não afeta imports validados. |
| `DELETE /automated-data-sources/{id}` | Remove fonte se não houver imports vinculados. |
| `POST /automated-data-sources/{id}/run` | Executa importação manual. |
| `GET /automated-record-imports` | Lista imports. Filtros: `automated_data_source_id`, `emission_record_id`, `status`, `external_id`. |
| `POST /automated-record-imports` | Cria importação manualmente (uso avançado). |
| `GET /automated-record-imports/{id}` | Retorna um import. |
| `PUT /automated-record-imports/{id}` | Atualiza importação somente se `status = "imported"`. |
| `DELETE /automated-record-imports/{id}` | Remove importação somente se `status = "imported"`. |
| `POST /automated-record-imports/{id}/validate` | Valida importação e cria/atualiza `EmissionRecord`. |
| `POST /automated-record-imports/{id}/invalidate` | *(Futuro)* Reverte validação, se permitido. |

### 3.2 Telas

#### Lista de Fontes DW

- Tabela com nome, query resumida, status (ativo/inativo), última execução, próxima execução.
- Ações: editar, excluir (se permitido), executar importação manual.
- Botão para criar nova fonte.

#### Formulário de Fonte DW

- Campos: nome, query SQL, agendamento, configuração JSON, ativo.
- Validação de nome único e sintaxe básica da query.
- Área para testar conexão/executar preview.

#### Lista de Registros Importados

- Filtros: fonte, status, `external_id`, período.
- Colunas: fonte, `external_id`, status, data de importação, data de validação, erros.
- Ações em massa: validar selecionados.
- Ação individual: detalhar, validar, reprocessar.

#### Detalhe do Registro Importado

- Exibição de `raw_data` e `mapped_data` formatados.
- Lista de `validation_errors`.
- Botão "Validar" quando status for `"imported"`.
- Indicador visual de imutabilidade quando status for `"validated"`.

### 3.3 Schemas

- `AutomatedDataSourceBase`: `name`, `query`, `schedule` (opcional), `config` (opcional), `is_active`.
- `AutomatedRecordImportBase`: `automated_data_source_id`, `external_id`, `raw_data` (opcional), `mapped_data` (opcional).
- `AutomatedDataSourceRunResponse`: `processed`, `created`, `updated`, `ignored`, `errors`.
- `AutomatedRecordImportValidateResponse`: `id`, `status`, `emission_record_id`, `validated_at`, `validation_errors`.

## 4. Indicações de Testes

### 4.1 CRUD de Fontes DW

- Criar fonte com sucesso.
- Criar fonte com `name` duplicado → 422.
- Atualizar query e agendamento.
- Inativar fonte e garantir que agendamento não execute.
- Excluir fonte sem imports → sucesso.
- Excluir fonte com imports vinculados → 409.

### 4.2 Importação e Sincronização

- Execução manual retorna resumo correto.
- Importação retorna 0 registros → resumo vazio.
- Registro com `external_id` novo → cria import.
- Registro com `external_id` existente e status `"imported"` → atualiza `raw_data` e `mapped_data`.
- Registro com `external_id` existente e status `"validated"` → ignora ou cria nova versão conforme config.
- Dados brutos são preservados em `raw_data`.

### 4.3 Validação Obrigatória

- Import sem validação não gera `EmissionRecord`.
- Validação com dados completos e válidos → cria `EmissionRecord` e muda status para `"validated"`.
- Validação com campos obrigatórios ausentes → mantém `"imported"` e preenche `validation_errors`.
- Validação com unidade não convertível → registro de erro.
- Validação de múltiplos registros em lote.

### 4.4 Imutabilidade

- `PUT` em import `"validated"` → 409.
- `DELETE` em import `"validated"` → 409.
- Tentativa de edição direta de `mapped_data` via API → 409.
- Interface desabilita ações de edição/exclusão para registros validados.

### 4.5 Agendamento

- Fonte inativa não é executada pelo agendador.
- Fonte sem `schedule` só executa via endpoint manual.
- Atualização correta de `last_run_at` e `next_run_at`.

### 4.6 Integridade e Auditoria

- Excluir `EmissionRecord` vinculado a import validado → 409 (via `RESTRICT`).
- `raw_data` reflete exatamente o retorno do DW no momento da importação.
- `validated_at` é preenchido automaticamente.

## 5. Critérios de Aceitação

- [ ] Fontes DW/BigQuery são cadastráveis com nome único, query e configuração de mapeamento.
- [ ] Importações manuais e agendadas criam `AutomatedRecordImport` vinculado à fonte.
- [ ] Cada import é único por fonte e `external_id`.
- [ ] Validação é obrigatória antes que o registro vire um `EmissionRecord` oficial.
- [ ] Validação bem-sucedida cria/atualiza `EmissionRecord` e transiciona o status para `"validated"`.
- [ ] Registros `"validated"` não são editáveis nem excluíveis pelo usuário.
- [ ] Dados brutos (`raw_data`) e mapeados (`mapped_data`) são preservados para auditoria.
- [ ] Exclusão de fonte é bloqueada enquanto houver imports vinculados.
- [ ] Interface possui telas de configuração, execução, listagem de imports e validação.

## 6. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md)
- [SDD-009 — Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)
- [SDD-016 — Modelagem de Registros Automáticos e Integração DW](./SDD-016-modelagem-registros-automaticos-integracao-dw.md)
- [SDD-017 — Modelagem de Períodos e Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md)

## 7. Decisões de Design

- **Separação entre ingestão e validação:** o registro importado só entra no inventário oficial após ação explícita de validação, reduzindo o risco de poluição por dados ruins do DW.
- **Imutabilidade após validação:** protege a auditabilidade do cálculo de emissões e evita que registros automáticos sejam alterados manualmente sem controle.
- **`external_id` como chave natural:** garante idempotência e permite reprocessamento sem duplicar registros.
- **`config` e campos JSON genéricos:** permitem adaptar a fonte a diferentes estruturas de DW/BigQuery sem alterar o schema do banco.
- **Execução manual e agendada coexistem:** fontes podem ser testadas manualmente antes de serem agendadas.
- **Status explícito `"imported"` / `"validated"`:** torna visível o estado de cada registro e facilita dashboards de pending validation.

## 8. Exemplos

### 8.1 Criar uma fonte DW no BigQuery

```http
POST /automated-data-sources
Content-Type: application/json

{
  "name": "Consumo de Energia - Unidades",
  "query": "SELECT bu_code, year, month, kwh FROM bigquery.energy_consumption WHERE source = 'invoice'",
  "schedule": "0 3 5 * *",
  "config": {
    "connection": "bigquery_readonly",
    "external_id_columns": ["bu_code", "year", "month"],
    "column_mapping": {
      "business_unit_code": "bu_code",
      "year": "year",
      "month": "month",
      "input_value": "kwh",
      "input_unit": "kWh"
    }
  },
  "is_active": 1
}
```

### 8.2 Executar importação manual

```http
POST /automated-data-sources/4/run
```

Resposta:
```json
{
  "processed": 85,
  "created": 80,
  "updated": 5,
  "ignored": 0,
  "errors": 0
}
```

### 8.3 Validar um registro importado

```http
POST /automated-record-imports/77/validate
```

Resposta quando válido:
```json
{
  "id": 77,
  "status": "validated",
  "emission_record_id": 302,
  "validated_at": "2026-06-15T11:30:00",
  "validation_errors": null
}
```

Resposta quando inválido:
```json
{
  "id": 77,
  "status": "imported",
  "emission_record_id": null,
  "validated_at": null,
  "validation_errors": [
    "input_unit 'kwh' não possui conversão para a unidade esperada do indicador"
  ]
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Criação inicial do requisito funcional de registros automáticos DW/BigQuery. |
