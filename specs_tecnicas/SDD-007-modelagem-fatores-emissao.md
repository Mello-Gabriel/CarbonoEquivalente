# SDD-007 — Modelagem de Fatores de Emissão

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-007 |
| Título | Modelagem de Fatores de Emissão |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O cálculo de emissões de GEE depende de fatores de emissão confiáveis, versionados e organizados. Sem uma modelagem clara:

- Não há separação entre a classificação do fator e o valor propriamente dito.
- Um mesmo fator precisa suportar múltiplos gases (CO₂, CH₄, N₂O etc.) com valores distintos.
- Fatores podem variar por escopo, categoria, tecnologia, combustível, ano e até mês, dificultando a busca do fator correto no momento do cálculo.
- A ausência de um identificador canônico (`fe_id`) dificulta rastrear qual fator foi aplicado em cada resultado calculado.

### 1.2 Solução

Criar três entidades principais:

- **`emission_factor_category`**: classificação opcional do fator (ex.: oficial, estimado, importado, temporário).
- **`emission_factor`**: cabeçalho do fator, contendo metadados de escopo, categoria, tecnologia, combustível, unidade do indicador, ano, mês e o identificador canônico `fe_id`.
- **`emission_factor_gas`**: linhas do fator, vinculando cada gás ao seu valor numérico.

Essa estrutura permite fatores anuais ou mensais, multigás, e mantém rastreabilidade dos fatores aplicados nos resultados de emissão.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### EmissionFactorCategory

- `code` é único no sistema.
- `name` é obrigatório.
- `description` é opcional.
- A exclusão é bloqueada se existirem fatores de emissão vinculados (`RESTRICT` no banco + verificação manual na API).

#### EmissionFactor

- `fe_id` é único e obrigatório; representa o identificador canônico do fator.
- `scope_id`, `category_id`, `technology_id`, `fuel_id`, `indicator_unit` e `year` são obrigatórios.
- `emission_factor_category_id` é opcional; quando informado, vincula o fator a uma categoria de fator. Se a categoria for removida, o campo é definido como `NULL` (`SET NULL`).
- `month` é opcional. Quando preenchido, representa um fator mensal; quando `NULL`, representa um fator anual.
- A combinação de dimensões (`scope_id`, `category_id`, `technology_id`, `fuel_id`, `indicator_unit`, `year`, `month`) deve ser única no sistema, considerando `month IS NULL` como anual.
- A exclusão de um fator é bloqueada se ele estiver vinculado a `LocalIndicatorEmissionFactor`, `EmissionResult` ou outros registros dependentes (`RESTRICT`).
- Os gases do fator (`EmissionFactorGas`) são removidos em cascata ao excluir o fator.

#### EmissionFactorGas

- Pertence obrigatoriamente a um `EmissionFactor` e a um `GasDefinition`.
- A combinação (`emission_factor_id`, `gas_id`) deve ser única.
- `value` é obrigatório e representa o fator de emissão para aquele gás.
- A exclusão do fator pai remove automaticamente os gases (`CASCADE`).
- A exclusão de um `GasDefinition` é bloqueada enquanto houver fatores de emissão vinculados (`RESTRICT`).

### 2.2 Resolução de Fator no Cálculo

No momento do cálculo (conforme [SDD-111](./SDD-111-rf-calculo-emissoes.md)):

1. Resolve-se o fator aplicável ao indicador e ao ano (via `LocalIndicatorEmissionFactor` ou fator padrão do molde).
2. Dentre os fatores disponíveis, prioriza-se o fator mensal (`month` igual ao mês do registro) sobre o fator anual (`month IS NULL`).
3. Para cada gás em `EmissionFactorGas`, aplica-se o valor ao consumo convertido e ao GWP correspondente.

### 2.3 Fluxos de Erro

- Criar fator com `fe_id` duplicado → erro de integridade (400).
- Criar fator com dimensão duplicada (escopo, categoria, tecnologia, combustível, unidade, ano, mês) → erro de integridade (400).
- Excluir `EmissionFactorCategory` com fatores vinculados → 409 com mensagem em português.
- Excluir `EmissionFactor` vinculado a `LocalIndicatorEmissionFactor` ou `EmissionResult` → 409.
- Excluir `GasDefinition` vinculado a `EmissionFactorGas` → 409.

## 3. Modelagem de Dados

### 3.1 Tabela `emission_factor_category`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `code` | `String` | Sim | `UNIQUE`, não nulo | Código único da categoria. |
| `name` | `String` | Sim | não nulo | Nome descritivo. |
| `description` | `String` | Não | nullable | Descrição opcional. |

**Relacionamentos:**
- `emission_factors` → `EmissionFactor` (1:N, `SET NULL`).

### 3.2 Tabela `emission_factor`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `fe_id` | `String` | Sim | `UNIQUE`, não nulo | Identificador canônico do fator. |
| `emission_factor_category_id` | `Integer` | Não | FK → `emission_factor_category.id`, `SET NULL` | Categoria de classificação. |
| `scope_id` | `Integer` | Sim | FK → `scope.id`, `RESTRICT` | Escopo de emissão. |
| `category_id` | `Integer` | Sim | FK → `category.id`, `RESTRICT` | Categoria de emissão. |
| `technology_id` | `Integer` | Sim | FK → `technology.id`, `RESTRICT` | Tecnologia. |
| `fuel_id` | `Integer` | Sim | FK → `fuel.id`, `RESTRICT` | Combustível. |
| `indicator_unit` | `String` | Sim | não nulo | Unidade de entrada do indicador à qual o fator se aplica. |
| `year` | `Integer` | Sim | não nulo | Ano de vigência. |
| `month` | `Integer` | Não | nullable | Mês de vigência; `NULL` indica fator anual. |

**Constraints adicionais:**
- `UniqueConstraint("scope_id", "category_id", "technology_id", "fuel_id", "indicator_unit", "year", "month")`.

**Relacionamentos:**
- `emission_factor_category` → `EmissionFactorCategory` (N:1).
- `scope` → `Scope` (N:1).
- `category` → `Category` (N:1).
- `technology` → `Technology` (N:1).
- `fuel` → `Fuel` (N:1).
- `emission_factor_gases` → `EmissionFactorGas` (1:N, `CASCADE`).
- `local_indicator_emission_factors` → `LocalIndicatorEmissionFactor` (1:N, `RESTRICT`).
- `emission_results` → `EmissionResult` (1:N, `RESTRICT`).

### 3.3 Tabela `emission_factor_gas`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `emission_factor_id` | `Integer` | Sim | FK → `emission_factor.id`, `CASCADE` | Fator de emissão pai. |
| `gas_id` | `Integer` | Sim | FK → `gas_definition.id`, `RESTRICT` | Gás. |
| `value` | `Float` | Sim | não nulo | Valor do fator de emissão para o gás. |

**Constraints adicionais:**
- `UniqueConstraint("emission_factor_id", "gas_id")`.

**Relacionamentos:**
- `emission_factor` → `EmissionFactor` (N:1).
- `gas` → `GasDefinition` (N:1).

### 3.4 Diagrama Conceitual

```text
+---------------------------+       +----------------------+
| emission_factor_category  |<----->|    emission_factor   |
+---------------------------+  1:N  +----------------------+
                                             |       |
                                             |       |
                              +--------------+       v
                              |            +------------------+
                              |            |  emission_result |
                              |            +------------------+
                              v
                    +------------------+
                    | emission_factor_ |
                    |       gas        |
                    +------------------+
                              |
                              v
                    +------------------+
                    |  gas_definition  |
                    +------------------+
```

## 4. API / Interface

### 4.1 Endpoints de Categorias de Fator de Emissão

| Endpoint | Descrição |
|----------|-----------|
| `GET /emission-factor-categories` | Lista todas as categorias. |
| `POST /emission-factor-categories` | Cria uma categoria. |
| `GET /emission-factor-categories/{id}` | Retorna uma categoria. |
| `PUT /emission-factor-categories/{id}` | Atualiza uma categoria. |
| `DELETE /emission-factor-categories/{id}` | Remove a categoria se não houver fatores vinculados. |

### 4.2 Endpoints de Fatores de Emissão

| Endpoint | Descrição |
|----------|-----------|
| `GET /emission-factors` | Lista fatores. Filtros: `scope_id`, `category_id`, `technology_id`, `fuel_id`, `year`. |
| `POST /emission-factors` | Cria um fator com seus gases. |
| `GET /emission-factors/{id}` | Retorna um fator. |
| `PUT /emission-factors/{id}` | Atualiza metadados do fator. |
| `DELETE /emission-factors/{id}` | Remove o fator e seus gases se não houver dependências. |

### 4.3 Schemas

- `EmissionFactorCategoryBase`: `code`, `name`, `description`.
- `EmissionFactorCategoryResponse`: `id`, campos do base.
- `EmissionFactorGasBase`: `gas_id`, `value`.
- `EmissionFactorBase`: `fe_id`, `emission_factor_category_id`, `scope_id`, `category_id`, `technology_id`, `fuel_id`, `indicator_unit`, `year`, `month`.
- `EmissionFactorCreate`: herda `EmissionFactorBase` + `gases: list[EmissionFactorGasBase]`.
- `EmissionFactorResponse`: `id`, campos do base.

> **Nota:** Não há endpoints diretos para `emission_factor_gas`; os gases são gerenciados no momento da criação do fator (`POST /emission-factors`). Atualizações pontuais de gases podem ser feitas recriando o fator ou por manipulação direta no banco.

## 5. Indicações de Testes

### 5.1 Integridade Referencial

- Excluir `EmissionFactorCategory` com fatores vinculados → 409.
- Excluir `EmissionFactor` vinculado a `LocalIndicatorEmissionFactor` → 409.
- Excluir `EmissionFactor` vinculado a `EmissionResult` → 409.
- Excluir `EmissionFactor` sem dependências → gases removidos em cascata.
- Excluir `GasDefinition` vinculado a `EmissionFactorGas` → 409.

### 5.2 Unicidade

- `fe_id` duplicado → erro.
- Combinação de dimensões (`scope_id`, `category_id`, `technology_id`, `fuel_id`, `indicator_unit`, `year`, `month`) duplicada → erro.
- `EmissionFactorGas` duplicado por (`emission_factor_id`, `gas_id`) → erro.

### 5.3 Resolução de Fator

- Fator mensal é priorizado sobre o anual para o mesmo mês.
- Fator anual é usado quando não existe fator mensal.
- Ausência de fator aplicável → 422 no cálculo.

### 5.4 CRUD

- Criar fator sem gases → permitido (mas inútil para cálculo).
- Criar fator com múltiplos gases → gases persistidos corretamente.
- Atualizar metadados via `PUT` sem afetar gases.
- Listar com filtros retorna apenas os registros esperados.

## 6. Critérios de Aceitação

- [ ] Tabela `emission_factor_category` permite classificar fatores de emissão.
- [ ] Tabela `emission_factor` armazena metadados e identificador canônico `fe_id`.
- [ ] Tabela `emission_factor_gas` armazena valores por gás sem duplicidade.
- [ ] Fator mensal tem prioridade sobre fator anual no cálculo.
- [ ] Exclusão de categoria ou fator respeita as restrições de integridade.
- [ ] Gases são removidos em cascata ao excluir o fator.
- [ ] Endpoints `GET/POST/PUT/DELETE` de categorias e fatores estão disponíveis.
- [ ] Schema `EmissionFactorCreate` aceita a lista de gases na criação.

## 7. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md)
- [SDD-001 — Escopos e Categorias](./SDD-001-modelagem-escopos-categorias.md)
- [SDD-003 — Atividades e Tecnologias](./SDD-003-modelagem-atividades-tecnologias.md)
- [SDD-004 — Equipamentos, Tipos e Combustíveis](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md)
- [SDD-006 — Gases e GWP](./SDD-006-modelagem-gases-gwp.md)
- [SDD-008 — Indicadores](./SDD-008-modelagem-indicadores.md)
- [SDD-009 — Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)
- [SDD-111 — Cálculo de Emissões](./SDD-111-rf-calculo-emissoes.md)

## 8. Decisões de Design

- **`fe_id` como identificador canônico:** permite rastrear de forma legível qual fator foi aplicado em cada `EmissionResult`, além do `id` interno.
- **Separação categoria/fator/gás:** a categoria é opcional (`SET NULL`) para não impedir a classificação e remoção de categorias obsoletas; os gases são fortemente vinculados ao fator (`CASCADE`) porque não têm vida independente.
- **Fator mensal e anual na mesma tabela:** o campo `month` nullable simplifica a resolução (mensal primeiro, anual como fallback) sem necessidade de tabela separada.
- **Unicidade por dimensão completa:** evita cadastro duplicado de fatores para a mesma combinação de escopo, categoria, tecnologia, combustível, unidade, ano e mês.
- **RESTRICT em entidades mestre:** escopo, categoria, tecnologia, combustível e gás não podem ser removidos enquanto existirem fatores dependentes, protegendo a integridade do inventário.
- **Cálculo manual e explícito:** conforme [SDD-111](./SDD-111-rf-calculo-emissoes.md), o fator não é aplicado automaticamente ao salvar um registro; o usuário dispara o cálculo.

## 9. Exemplos

### 9.1 Criar uma categoria de fator

```http
POST /emission-factor-categories
Content-Type: application/json

{
  "code": "IPCC_2024",
  "name": "Fator IPCC 2024",
  "description": "Fatores oficiais do IPCC atualizados em 2024."
}
```

### 9.2 Criar um fator de emissão com múltiplos gases

```http
POST /emission-factors
Content-Type: application/json

{
  "fe_id": "FE_COMB_EST_GNV_2024",
  "emission_factor_category_id": 1,
  "scope_id": 1,
  "category_id": 1,
  "technology_id": 2,
  "fuel_id": 3,
  "indicator_unit": "m3",
  "year": 2024,
  "month": null,
  "gases": [
    { "gas_id": 1, "value": 2.020 },
    { "gas_id": 2, "value": 0.045 },
    { "gas_id": 3, "value": 0.003 }
  ]
}
```

### 9.3 Listar fatores por tecnologia e ano

```http
GET /emission-factors?technology_id=2&year=2024
```

### 9.4 Excluir uma categoria bloqueada

```http
DELETE /emission-factor-categories/1
```

Resposta (409):
```json
{
  "detail": "Não é possível excluir 'IPCC_2024': possui fatores de emissão (3 registro(s)) vinculado(s). Remova ou reatribua antes de excluir."
}
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial das tabelas `emission_factor_category`, `emission_factor` e `emission_factor_gas`. |
