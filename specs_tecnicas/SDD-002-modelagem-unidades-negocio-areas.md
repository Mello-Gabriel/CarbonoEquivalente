# SDD-002: Modelagem de Unidades de Negócio e Áreas

## 1. Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-002 |
| Título | Modelagem de Unidades de Negócio e Áreas |
| Versão | 1.1 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 2. Contexto e Motivação

### 2.1 Dor
O inventário de GEE precisa vincular emissões a estruturas organizacionais reais (unidades de negócio, fábricas, áreas operacionais). Sem uma modelagem padronizada, cada indicador/registro poderia ser associado a entidades sem hierarquia, tipo ou limites claros, dificultando consolidação, filtragem e atribuição de responsabilidade.

### 2.2 Solução
Criar quatro tabelas relacionadas:

- `bu_type` — classifica as unidades de negócio (ex.: fábrica, escritório, unidade produtiva).
- `business_unit` — representa a unidade de negócio propriamente dita, com auto-relacionamento para hierarquia e tipo opcional.
- `area` — representa áreas operacionais ou administrativas.
- `area_business_unit` — associação N:M entre áreas e unidades de negócio, permitindo que uma área atenda a várias BUs e vice-versa.

## 3. Comportamento Esperado

### 3.1 Regras

- `bu_type.code` e `business_unit.code` devem ser únicos no sistema.
- `business_unit.country` é **obrigatório** no cadastro de toda BU (classificação de país). Recomenda-se o código ISO 3166-1 alpha-2.
- `area.code` deve ser único no sistema.
- `business_unit.type_id` é opcional (`SET NULL` ao excluir o tipo).
- `business_unit.parent_id` é opcional (`SET NULL` ao excluir o pai), permitindo estrutura hierárquica.
- Uma área pode estar vinculada a zero ou mais unidades de negócio.
- A exclusão de uma área remove automaticamente seus vínculos em `area_business_unit` (`CASCADE`).
- A exclusão de uma `business_unit` remove automaticamente seus vínculos em `area_business_unit` (`CASCADE`).
- A exclusão de `business_unit` é bloqueada se existirem `LocalIndicator` vinculados (verificação manual na API).
- A exclusão de `area` é bloqueada se existirem `Activity` vinculadas.
- A exclusão de `bu_type` é bloqueada se existirem `BusinessUnit` vinculadas.

### 3.2 Fluxos Principais

1. CRUD de `bu_type`.
2. CRUD de `business_unit` com definição de tipo e pai opcionais.
3. CRUD de `area`, informando os `business_unit_ids` vinculados.
4. Listagem de áreas filtrada por `business_unit_id`.

### 3.3 Fluxos Alternativos e de Erro

- Excluir `bu_type` com unidades de negócio vinculadas → HTTP 409 com mensagem em português.
- Excluir `business_unit` com `LocalIndicator` vinculados → HTTP 409.
- Excluir `area` com `Activity` vinculadas → HTTP 409.
- Criar ou atualizar `business_unit` sem `country` → HTTP 422 (campo obrigatório).
- Atualizar `area` com `business_unit_ids` vazio → remove todos os vínculos.
- Criar `area` com `business_unit_ids` vazio → cria área sem vínculos.

## 4. Modelagem de Dados

### 4.1 Tabela `bu_type`

| Coluna | Tipo | Nullable | Constraints | Descrição |
|--------|------|----------|-------------|-----------|
| `id` | `Integer` | Não | PK | Identificador único. |
| `code` | `String` | Não | Único | Código do tipo de BU. |
| `name` | `String` | Não | — | Nome do tipo de BU. |

**Relacionamentos:**

- `business_units`: 1:N para `business_unit`.

### 4.2 Tabela `business_unit`

| Coluna | Tipo | Nullable | Constraints | Descrição |
|--------|------|----------|-------------|-----------|
| `id` | `Integer` | Não | PK | Identificador único. |
| `type_id` | `Integer` | Sim | FK → `bu_type.id`, `SET NULL` | Tipo da unidade de negócio. |
| `parent_id` | `Integer` | Sim | FK → `business_unit.id`, `SET NULL` | Unidade de negócio pai. |
| `code` | `String` | Não | Único | Código da BU. |
| `name` | `String` | Não | — | Nome da BU. |
| `country` | `String` | Não | não nulo | País da BU (classificação obrigatória). Recomenda-se código ISO 3166-1 alpha-2 (ex.: `BR`, `US`). |

**Relacionamentos:**

- `type`: N:1 para `bu_type`.
- `parent`: auto-relacionamento N:1 (hierarquia).
- `children`: auto-relacionamento 1:N.
- `areas`: N:M via `area_business_unit`.
- `local_indicators`: 1:N para `local_indicator`.

### 4.3 Tabela `area`

| Coluna | Tipo | Nullable | Constraints | Descrição |
|--------|------|----------|-------------|-----------|
| `id` | `Integer` | Não | PK | Identificador único. |
| `code` | `String` | Não | Único | Código da área. |
| `name` | `String` | Não | — | Nome da área. |
| `description` | `String` | Sim | — | Descrição opcional. |

**Relacionamentos:**

- `business_units`: N:M via `area_business_unit`.
- `activities`: 1:N para `activity`.

### 4.4 Tabela `area_business_unit`

Tabela de associação N:M entre `area` e `business_unit`.

| Coluna | Tipo | Nullable | Constraints | Descrição |
|--------|------|----------|-------------|-----------|
| `area_id` | `Integer` | Não | PK, FK → `area.id`, `CASCADE` | Identificador da área. |
| `business_unit_id` | `Integer` | Não | PK, FK → `business_unit.id`, `CASCADE` | Identificador da BU. |

## 5. API / Interface

### 5.1 Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/bu-types` | Lista todos os tipos de BU. |
| GET | `/bu-types/{id}` | Retorna um tipo de BU. |
| POST | `/bu-types` | Cria um tipo de BU. |
| PUT | `/bu-types/{id}` | Atualiza um tipo de BU. |
| DELETE | `/bu-types/{id}` | Remove um tipo de BU. |
| GET | `/business-units` | Lista BUs, com filtros opcionais `type_id` e `parent_id`. |
| GET | `/business-units/{id}` | Retorna uma BU. |
| POST | `/business-units` | Cria uma BU. |
| PUT | `/business-units/{id}` | Atualiza uma BU. |
| DELETE | `/business-units/{id}` | Remove uma BU. |
| GET | `/areas` | Lista áreas, com filtro opcional `business_unit_id`. |
| GET | `/areas/{id}` | Retorna uma área com os IDs das BUs vinculadas. |
| POST | `/areas` | Cria uma área e seus vínculos com BUs. |
| PUT | `/areas/{id}` | Atualiza uma área e seus vínculos com BUs. |
| DELETE | `/areas/{id}` | Remove uma área e seus vínculos. |

### 5.2 Schemas

```python
class BuTypeBase(OrmBase):
    code: str
    name: str

class BuTypeResponse(BuTypeBase):
    id: int

class BusinessUnitBase(OrmBase):
    type_id: int | None = None
    parent_id: int | None = None
    code: str
    name: str
    country: str  # obrigatório (ISO 3166-1 alpha-2 recomendado)

class BusinessUnitResponse(BusinessUnitBase):
    id: int

class AreaBase(OrmBase):
    code: str
    name: str
    description: str | None = None
    business_unit_ids: list[int] = []

class AreaResponse(OrmBase):
    id: int
    code: str
    name: str
    description: str | None = None
    business_unit_ids: list[int] = []
```

### 5.3 Comportamentos Específicos da API

- Ao criar ou atualizar uma `Area`, o campo `business_unit_ids` é extraído do payload, a entidade é persistida e os registros em `area_business_unit` são sincronizados (limpa os antigos e recria os novos).
- Ao excluir uma `Area`, os vínculos em `area_business_unit` são removidos manualmente antes da exclusão da entidade.

## 6. Indicações de Testes

- Testes unitários para criação, leitura, atualização e exclusão de `bu_type`, `business_unit` e `area`.
- Testes de integração para:
  - Hierarquia de `business_unit` (`parent_id`).
  - Associação N:M entre `area` e `business_unit`.
  - Filtros de listagem (`type_id`, `parent_id`, `business_unit_id`).
  - Bloqueio de exclusão quando há dependências (`LocalIndicator`, `Activity`, `BusinessUnit`).
  - `SET NULL` ao excluir `bu_type` ou `business_unit` pai.
  - `CASCADE` ao excluir `area` ou `business_unit`.
- Edge cases:
  - `area` sem vínculos (`business_unit_ids = []`).
  - `business_unit` sem tipo e sem pai.
  - Código duplicado para `bu_type`, `business_unit` e `area`.

## 7. Critérios de Aceitação

- [ ] As tabelas `bu_type`, `business_unit`, `area` e `area_business_unit` existem com as colunas, constraints e relacionamentos descritos.
- [ ] Os endpoints de CRUD para as três entidades principais estão funcionais.
- [ ] A associação entre área e unidades de negócio é criada, atualizada e removida corretamente.
- [ ] A exclusão de `bu_type`, `business_unit` e `area` respeita as regras de bloqueio e integridade referencial.
- [ ] O schema de resposta de `area` inclui a lista de `business_unit_ids`.

## 8. Dependências

- [SDD-001 — Modelagem de Escopos e Categorias](./SDD-001-modelagem-escopos-categorias.md) (pré-requisito conceitual para a estrutura de classificação).
- [SDD-003 — Modelagem de Atividades e Tecnologias](./SDD-003-modelagem-atividades-tecnologias.md) (dependência de `activity`).
- [SDD-004 — Modelagem de Equipamentos, Tipos e Combustíveis](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md) (dependência de `equipment`).
- [SDD-008 — Modelagem de Indicadores](./SDD-008-modelagem-indicadores.md) (utiliza `business_unit` via `local_indicator`).

## 9. Decisões de Design

- **Auto-relacionamento em `business_unit`:** permite modelar hierarquias organizacionais sem tabela extra.
- **Tipo de BU opcional (`SET NULL`):** uma BU pode existir mesmo que seu tipo seja removido.
- **Associação N:M explícita:** a tabela `area_business_unit` é declarada manualmente, oferecendo controle total sobre os eventos de `CASCADE`.
- **Sincronização manual dos vínculos:** a API remove e recria os registros de `area_business_unit` no `POST`/`PUT` de `area`, simplificando a lógica de atualização.
- **Bloqueio de exclusão na API:** mesmo com `RESTRICT`/`SET NULL` no banco, a aplicação verifica dependências e retorna mensagens em português.

## 10. Exemplos

### 10.1 Criação de Tipo de BU

```json
POST /bu-types
{
  "code": "FAB",
  "name": "Fábrica"
}
```

### 10.2 Criação de Unidade de Negócio

```json
POST /business-units
{
  "type_id": 1,
  "parent_id": null,
  "code": "BU-001",
  "name": "Fábrica Suzano - Limeira",
  "country": "BR"
}
```

### 10.3 Criação de Área com Vínculos

```json
POST /areas
{
  "code": "AREA-001",
  "name": "Caldeira Principal",
  "description": "Área de geração de vapor",
  "business_unit_ids": [1, 2]
}
```

### 10.4 Resposta de Área

```json
{
  "id": 1,
  "code": "AREA-001",
  "name": "Caldeira Principal",
  "description": "Área de geração de vapor",
  "business_unit_ids": [1, 2]
}
```

### 10.5 Erro de Exclusão Bloqueada

```json
DELETE /bu-types/1
HTTP 409
{
  "detail": "Não é possível excluir 'Fábrica': possui unidades de negócio (1 registro(s): \"Fábrica Suzano - Limeira\") vinculado(s). Remova ou reatribua antes de excluir."
}
```

## 11. Histórico de Revisões

| Versão | Data | Autor | Descrição |
|--------|------|-------|-----------|
| 1.0 | 2026-06-15 | Equipe SDD | Criação inicial: modelagem de unidades de negócio e áreas. |
| 1.1 | 2026-06-16 | Evolução | Inclusão da coluna `country` (classificação de país) em `business_unit`, obrigatória no cadastro. |
