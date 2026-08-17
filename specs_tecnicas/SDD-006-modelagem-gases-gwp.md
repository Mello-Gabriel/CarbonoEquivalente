# SDD-006 — Modelagem de Gases e GWP

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-006 |
| Título | Modelagem de Gases e GWP |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O cálculo de emissões em CO₂e depende de cada gás de efeito estufa (GEE) e do seu **potencial de aquecimento global (GWP)**, que varia conforme a versão do relatório de avaliação do IPCC (AR4, AR5, AR6). Sem essa modelagem:

- Não haveria uma definição central e única de cada gás monitorado.
- Os valores de GWP ficariam dispersos e sem controle de versão, comprometendo a rastreabilidade e auditabilidade dos cálculos.
- Fatores de emissão e resultados de cálculo não teriam uma referência canônica de gás.

### 1.2 Solução

Modelar duas tabelas relacionadas:

- `gas_definition` — definição central de cada gás, servindo de ponte para fatores de emissão, GWP e resultados.
- `gwp` — valor de GWP por gás e versão do relatório de avaliação (AR).

## 2. Comportamento Esperado

### 2.1 Regras

- `gas_definition.column_name` é único e identifica tecnicamente o gás (ex.: `co2`, `ch4`, `n2o`).
- `gas_definition.display_name` é o rótulo de exibição (ex.: `Dióxido de Carbono`, `Metano`).
- `gas_definition.formula` é opcional (ex.: `CO₂`, `CH₄`).
- `gwp.gas_id` referencia obrigatoriamente um `gas_definition` com `RESTRICT`.
- A combinação (`gas_id`, `ar_version`) em `gwp` deve ser única.
- A exclusão de um `gas_definition` é bloqueada se existirem registros em `gwp` ou `emission_factor_gas` vinculados.
- A exclusão de um `gwp` é bloqueada se existirem registros dependentes (por exemplo, resultados de emissão que referenciem o gás; o bloqueio ocorre via `RESTRICT` da FK em `emission_result.gas_id`).

### 2.2 Fluxos Principais

1. CRUD de `gas_definition`.
2. CRUD de `gwp`, informando `gas_id`, `ar_version` e `gwp_value`.
3. Listagem de GWP filtrada opcionalmente por `gas_id` e/ou `ar_version`.
4. Consulta do valor de GWP por (`gas_id`, `ar_version`) durante o cálculo de emissões ([SDD-111](./SDD-111-rf-calculo-emissoes.md)).

### 2.3 Fluxos Alternativos e de Erro

- Tentar excluir `gas_definition` com GWP ou fatores de emissão vinculados → HTTP 409 com mensagem em português indicando os vínculos.
- Criar `gwp` duplicado por (`gas_id`, `ar_version`) → erro de integridade do banco (HTTP 400).
- Criar `gas_definition` com `column_name` duplicado → erro de integridade do banco (HTTP 400).
- `gas_id` inexistente em `gwp` → erro de integridade do banco (HTTP 400).

## 3. Modelagem de Dados

### 3.1 Tabela `gas_definition`

| Coluna | Tipo | Nullable | Constraints | Descrição |
|--------|------|----------|-------------|-----------|
| `id` | `Integer` | Não | PK | Identificador único. |
| `column_name` | `String` | Não | Único | Identificador técnico do gás (ex.: `co2`). |
| `display_name` | `String` | Não | — | Nome de exibição (ex.: `Dióxido de Carbono`). |
| `formula` | `String` | Sim | — | Fórmula química/de exibição (opcional). |

**Relacionamentos:**

- `gwps`: 1:N para `gwp`.
- `emission_factor_gases`: 1:N para `emission_factor_gas`.
- `emission_results`: 1:N para `emission_result`.

### 3.2 Tabela `gwp`

| Coluna | Tipo | Nullable | Constraints | Descrição |
|--------|------|----------|-------------|-----------|
| `id` | `Integer` | Não | PK | Identificador único. |
| `gas_id` | `Integer` | Não | FK → `gas_definition.id`, `RESTRICT` | Gás. |
| `ar_version` | `String` | Não | UK(`gas_id`, `ar_version`) | Versão do AR do IPCC (ex.: `AR5`). |
| `gwp_value` | `Float` | Não | — | Valor do GWP. |

**Relacionamentos:**

- `gas`: N:1 para `gas_definition`.

## 4. API / Interface

### 4.1 Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/gas-definitions` | Lista todos os gases. |
| GET | `/gas-definitions/{id}` | Retorna um gás pelo ID. |
| POST | `/gas-definitions` | Cria um gás. |
| PUT | `/gas-definitions/{id}` | Atualiza um gás. |
| DELETE | `/gas-definitions/{id}` | Remove um gás. |
| GET | `/gwp` | Lista GWP, com filtros opcionais `gas_id` e `ar_version`. |
| GET | `/gwp/{id}` | Retorna um GWP pelo ID. |
| POST | `/gwp` | Cria um GWP. |
| PUT | `/gwp/{id}` | Atualiza um GWP. |
| DELETE | `/gwp/{id}` | Remove um GWP. |

### 4.2 Schemas

```python
class GasDefinitionBase(OrmBase):
    column_name: str
    display_name: str
    formula: str | None = None

class GasDefinitionResponse(GasDefinitionBase):
    id: int

class GwpBase(OrmBase):
    gas_id: int
    ar_version: str
    gwp_value: float

class GwpResponse(GwpBase):
    id: int
```

### 4.3 Interface (Frontend)

- Tela **Definições de Gases** (`/gases`): lista gases, permite criar/editar/excluir `gas_definition` e importação em lote.
- Tela **Gases e GWP** (`/gwp`): exibe lado a lado as definições de gases e os valores de GWP; permite CRUD de ambos e importação em lote de GWP.
- Campos de GWP: seleção do gás, versão AR (`AR4`, `AR5`, `AR6`) e valor numérico.

## 5. Indicações de Testes

- CRUD completo de `gas_definition` e `gwp`.
- Listagem de GWP com filtros por `gas_id` e `ar_version`.
- Unicidade de `gas_definition.column_name`.
- Unicidade da combinação (`gas_id`, `ar_version`) em `gwp`.
- Bloqueio de exclusão de `gas_definition` quando existem GWP ou fatores de emissão vinculados.
- Validação de `gas_id` obrigatório e existente ao criar GWP.
- Cálculo de emissões recuperando o GWP correto conforme `ar_version`.

## 6. Critérios de Aceitação

- [ ] As tabelas `gas_definition` e `gwp` existem com colunas, constraints e relacionamentos descritos.
- [ ] Os endpoints de CRUD estão funcionais e suportam os filtros indicados.
- [ ] Cada gás possui no máximo um valor de GWP por versão de AR.
- [ ] A exclusão de gases respeita os bloqueios de integridade com mensagem em português.
- [ ] As telas de frontend permitem gerenciar gases e GWP de forma isolada ou conjunta.

## 7. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md) — convenções e glossário.
- [SDD-007 — Modelagem de Fatores de Emissão](./SDD-007-modelagem-fatores-emissao.md) — utiliza `gas_definition` via `emission_factor_gas`.
- [SDD-009 — Modelagem de Registros e Resultados](./SDD-009-modelagem-registros-resultados.md) — `emission_result` referencia `gas_definition`.
- [SDD-106 — RF Cadastro de Gases e GWP](./SDD-106-rf-cadastro-gases-gwp.md) — requisitos funcionais correspondentes.
- [SDD-111 — RF Cálculo de Emissões](./SDD-111-rf-calculo-emissoes.md) — consome GWP na conversão para CO₂e.

## 8. Decisões de Design

- **`gas_definition` como ponte central:** um único cadastro de gás é referenciado por fatores de emissão (`emission_factor_gas`), GWP e resultados (`emission_result`), evitando duplicação de nomes de gases.
- **GWP versionado por AR:** o controle por `ar_version` permite recalcular ou auditar emissões com a versão de GWP vigente, mantendo histórico de versões anteriores.
- **`column_name` como chave técnica:** embora o nome sugira uso em colunas de relatório, ele funciona como identificador canônico do gás no sistema.
- **Recomendação de evolução:** o design evoluído (ver `DIAGRAMA-ER.md`) prevê campos adicionais de classificação (`code`, `name`) para o gás; enquanto não adotados, `column_name` e `display_name` cumprem os papéis de chave técnica e rótulo.

## 9. Exemplos

### 9.1 Criar gás

```json
POST /gas-definitions
{
  "column_name": "ch4",
  "display_name": "Metano",
  "formula": "CH₄"
}
```

### 9.2 Criar GWP

```json
POST /gwp
{
  "gas_id": 2,
  "ar_version": "AR5",
  "gwp_value": 28.0
}
```

### 9.3 Listar GWP por gás e versão

```http
GET /gwp?gas_id=2&ar_version=AR5
```

## 10. Histórico de Revisões

| Versão | Data | Autor | Descrição |
|--------|------|-------|-----------|
| 1.0 | 2026-06-15 | Equipe SDD | Criação inicial: modelagem de gases e GWP. |
