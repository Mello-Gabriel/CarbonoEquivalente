# SDD-003 — Modelagem de Atividades e Tecnologias

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-003 |
| Título | Modelagem de Atividades e Tecnologias |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE precisa classificar as fontes de emissão de forma hierárquica e operacional. Sem uma modelagem clara de **atividades** e **tecnologias**:

- Não é possível agrupar indicadores por área e categoria de emissão.
- A relação entre uma atividade produtiva e a tecnologia associada fica implícita ou duplicada.
- Tipos de equipamento, fatores de emissão e indicadores operacionais (`LocalIndicator`) não conseguem se ancorar a uma tecnologia única.

### 1.2 Solução

Criar duas entidades principais:

- **`activity`**: representa uma atividade produtiva ou operacional, vinculada obrigatoriamente a uma **área** (`area`) e a uma **categoria** (`category`).
- **`technology`**: representa uma tecnologia ou processo aplicado a uma atividade. Cada tecnologia pode estar opcionalmente vinculada a uma única atividade (`1:1` opcional).

Essa separação permite reutilizar a mesma tecnologia conceitualmente e, ao mesmo tempo, definir qual tecnologia padrão está associada a uma atividade.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### Activity

- Pertence obrigatoriamente a uma `Area` (`area_id`) e a uma `Category` (`category_id`).
- O campo `code` deve ser único dentro da mesma área (`UniqueConstraint("area_id", "code")`).
- `name` é obrigatório.
- `description` é opcional.
- A exclusão de uma `Activity` é bloqueada se existirem `GlobalIndicator` vinculados.
- A exclusão de uma `Area` ou `Category` referenciadas é impedida pelo banco (`RESTRICT`).

#### Technology

- `name` é único no sistema.
- `description` é opcional.
- `activity_id` é opcional e, quando preenchido, deve referenciar uma `Activity` existente. A restrição é `UNIQUE`, garantindo que cada atividade tenha no máximo uma tecnologia associada diretamente.
- A exclusão da `Activity` associada não remove a tecnologia; o campo `activity_id` é definido como `NULL` (`ondelete="SET NULL"`).
- A exclusão de uma `Technology` é bloqueada se existirem:
  - `EquipmentType` vinculados;
  - `EmissionFactor` vinculados;
  - `LocalIndicator` vinculados.

### 2.2 Fluxos Principais

1. **Cadastro de atividade**: o usuário informa área, categoria, código e nome. O sistema valida a unicidade do código dentro da área.
2. **Cadastro de tecnologia**: o usuário informa nome e, opcionalmente, a atividade à qual a tecnologia se aplica.
3. **Atualização**: os campos editáveis são `area_id`, `category_id`, `code`, `name` e `description` (Activity) e `activity_id`, `name` e `description` (Technology).
4. **Exclusão**: o sistema verifica dependências e retorna erro `409 Conflict` caso existam registros dependentes.

### 2.3 Fluxos de Erro

- Tentativa de cadastrar `Activity` com (`area_id`, `code`) duplicado → `400 Bad Request` (erro de integridade).
- Tentativa de cadastrar `Technology` com `name` duplicado → `400 Bad Request`.
- Tentativa de excluir `Activity` com `GlobalIndicator` vinculado → `409 Conflict` com mensagem em português indicando os registros dependentes.
- Tentativa de excluir `Technology` com `EquipmentType`, `EmissionFactor` ou `LocalIndicator` vinculados → `409 Conflict`.
- Referência a `Area`, `Category` ou `Activity` inexistente em operações de criação/atualização → `400 Bad Request` (erro de integridade do banco).

## 3. Modelagem de Dados

### 3.1 Tabela `activity`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `area_id` | `Integer` | Sim | FK → `area.id`, `RESTRICT` | Área à qual a atividade pertence. |
| `category_id` | `Integer` | Sim | FK → `category.id`, `RESTRICT` | Categoria de emissão associada. |
| `code` | `String` | Sim | não nulo | Código da atividade (único por área). |
| `name` | `String` | Sim | não nulo | Nome descritivo da atividade. |
| `description` | `String` | Não | nullable | Descrição opcional. |

**Constraints adicionais:**
- `UniqueConstraint("area_id", "code")`.

**Relacionamentos:**
- `area` → `Area` (N:1).
- `category` → `Category` (N:1).
- `technology` → `Technology` (1:1 opcional, mapeado pelo lado `Technology.activity_id`).
- `global_indicators` → `GlobalIndicator` (1:N, `RESTRICT`).

### 3.2 Tabela `technology`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `activity_id` | `Integer` | Não | FK → `activity.id`, `SET NULL`, `UNIQUE` | Atividade associada (opcional, no máximo uma por atividade). |
| `name` | `String` | Sim | `UNIQUE`, não nulo | Nome único da tecnologia. |
| `description` | `String` | Não | nullable | Descrição opcional. |

**Constraints adicionais:**
- `UNIQUE` em `activity_id`.

**Relacionamentos:**
- `activity` → `Activity` (N:1 opcional).
- `equipment_types` → `EquipmentType` (1:N, `RESTRICT`).
- `emission_factors` → `EmissionFactor` (1:N, `RESTRICT`).
- `local_indicators` → `LocalIndicator` (1:N, `RESTRICT`).

### 3.3 Diagrama Conceitual

```text
+----------------+       +----------------+
|     Area       |<----->|    Activity    |
+----------------+  1:N  +----------------+
                               |    |
                               |    | 1:1 (opcional)
                               |    v
                               |  +----------------+
                               |  |   Technology   |
                               |  +----------------+
                               |         |
                               |         | 1:N
                               |         v
                               |  +----------------+
                               |  | EquipmentType  |
                               |  +----------------+
                               |
                               | 1:N
                               v
                         +----------------+
                         |    GlobalIndicator   |
                         +----------------+
```

## 4. API / Interface

### 4.1 Endpoints de `Activity`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/activities` | Lista atividades. Suporta filtro opcional por `area_id`. |
| `GET` | `/activities/{id}` | Retorna uma atividade pelo ID. |
| `POST` | `/activities` | Cria uma nova atividade. |
| `PUT` | `/activities/{id}` | Atualiza uma atividade existente. |
| `DELETE` | `/activities/{id}` | Remove uma atividade, desde que não tenha indicadores vinculados. |

### 4.2 Endpoints de `Technology`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/technologies` | Lista todas as tecnologias. |
| `GET` | `/technologies/{id}` | Retorna uma tecnologia pelo ID. |
| `POST` | `/technologies` | Cria uma nova tecnologia. |
| `PUT` | `/technologies/{id}` | Atualiza uma tecnologia existente. |
| `DELETE` | `/technologies/{id}` | Remove uma tecnologia, desde que não tenha dependências. |

### 4.3 Schemas de Validação (API)

#### ActivityBase

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `area_id` | `int` | Sim | ID da área. |
| `category_id` | `int` | Sim | ID da categoria. |
| `code` | `str` | Sim | Código da atividade. |
| `name` | `str` | Sim | Nome da atividade. |
| `description` | `str \| None` | Não | Descrição opcional. |

#### ActivityResponse

Herda de `ActivityBase` e adiciona:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador interno. |

#### TechnologyBase

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `activity_id` | `int \| None` | Não | ID da atividade associada. |
| `name` | `str` | Sim | Nome único da tecnologia. |
| `description` | `str \| None` | Não | Descrição opcional. |

#### TechnologyResponse

Herdade `TechnologyBase` e adiciona:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador interno. |

## 5. Indicações de Testes

### 5.1 Testes Unitários

- Criação de `Activity` com dados válidos.
- Criação de `Activity` com (`area_id`, `code`) duplicado deve falhar.
- Criação de `Technology` com `name` duplicado deve falhar.
- Criação de `Technology` com `activity_id` já utilizado deve falhar (restrição `UNIQUE`).

### 5.2 Testes de Integração

- CRUD completo via endpoints para `Activity` e `Technology`.
- Filtro `GET /activities?area_id={id}` retorna apenas atividades da área informada.
- Exclusão de `Activity` com `GlobalIndicator` vinculado retorna `409 Conflict`.
- Exclusão de `Technology` com `EquipmentType`, `EmissionFactor` ou `LocalIndicator` vinculados retorna `409 Conflict`.
- Exclusão de `Activity` associada a uma `Technology` define `activity_id` da tecnologia como `NULL`.

### 5.3 Edge Cases

- Tentativa de criar `Activity` referenciando `Area` ou `Category` inexistentes.
- Tentativa de criar `Technology` referenciando `Activity` inexistente.
- Atualização de `Activity` alterando `area_id` e `code` para uma combinação já existente.

## 6. Critérios de Aceitação

- [ ] As tabelas `activity` e `technology` são criadas conforme a modelagem descrita.
- [ ] Os endpoints REST para ambas as entidades respondem corretamente.
- [ ] A unicidade de `code` por área em `activity` é garantida.
- [ ] A unicidade de `name` em `technology` é garantida.
- [ ] A associação opcional `1:1` entre `Technology` e `Activity` funciona e respeita `SET NULL` na exclusão.
- [ ] As exclusões respeitam as regras de restrição e retornam mensagens em português.
- [ ] Os schemas de validação da API refletem fielmente o modelo de dados.

## 7. Dependências

- [SDD-001 — Modelagem de Escopos e Categorias](./SDD-001-modelagem-escopos-categorias.md): `activity.category_id` depende de `category`.
- [SDD-002 — Modelagem de Áreas e Unidades de Negócio](./SDD-002-modelagem-unidades-negocio-areas.md): `activity.area_id` depende de `area`.
- [SDD-004 — Modelagem de Tipos e Equipamentos](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md): `technology` é referenciada por `equipment_type`.
- [SDD-005 — Modelagem de Combustíveis e Conversões de Unidade](./SDD-005-modelagem-conversoes-unidade.md): indireta, via `equipment_type` e `emission_factor`.
- [SDD-008 — Modelagem de Indicadores](./SDD-008-modelagem-indicadores.md): `activity` e `technology` são referenciadas por `global_indicator` e `local_indicator`.

## 8. Decisões de Design

- **Relacionamento `Technology` → `Activity` como `1:1` opcional:** o campo `activity_id` em `technology` possui `unique=True`, garantindo que uma atividade tenha no máximo uma tecnologia diretamente associada. O `ondelete="SET NULL"` preserva a tecnologia caso a atividade seja removida.
- **Restrição de exclusão via aplicação:** embora o banco já utilize `RESTRICT` nas FKs, a API executa uma verificação manual de dependências para retornar mensagens de erro detalhadas em português.
- **Soft delete não aplicado:** as exclusões são físicas, conforme decisão transversal do sistema.
- **Mensagens em português:** exclusões bloqueadas retornam mensagens em português; erros genéricos de validação do framework de API/ORM permanecem em inglês.

## 9. Exemplos

### 9.1 Criação de Atividade

```json
POST /activities
{
  "area_id": 1,
  "category_id": 3,
  "code": "GERACAO_ENERGIA",
  "name": "Geração de Energia",
  "description": "Atividade de geração térmica de energia"
}
```

Resposta:

```json
{
  "id": 10,
  "area_id": 1,
  "category_id": 3,
  "code": "GERACAO_ENERGIA",
  "name": "Geração de Energia",
  "description": "Atividade de geração térmica de energia"
}
```

### 9.2 Criação de Tecnologia Vinculada à Atividade

```json
POST /technologies
{
  "activity_id": 10,
  "name": "Caldeira a Lenha",
  "description": "Tecnologia de queima de biomassa em caldeiras"
}
```

Resposta:

```json
{
  "id": 5,
  "activity_id": 10,
  "name": "Caldeira a Lenha",
  "description": "Tecnologia de queima de biomassa em caldeiras"
}
```

### 9.3 Erro de Exclusão

```json
DELETE /technologies/5
```

Resposta (HTTP 409):

```json
{
  "detail": "Não é possível excluir 'Caldeira a Lenha': possui tipos de equipamento (2 registro(s)) vinculado(s). Remova ou reatribua antes de excluir."
}
```

## 10. Histórico de Revisões

| Versão | Data | Autor | Alterações |
|--------|------|-------|------------|
| 1.0 | 2026-06-15 | — | Criação inicial da especificação. |
