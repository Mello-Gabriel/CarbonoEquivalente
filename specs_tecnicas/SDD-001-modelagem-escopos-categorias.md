# SDD-001 — Modelagem de Escopos e Categorias

## Identificação

| Campo  | Valor                             |
| ------ | --------------------------------- |
| ID     | SDD-001                           |
| Título | Modelagem de Escopos e Categorias |
| Versão | 1.0                               |
| Status | ~~Aprovado~~ Reprovado            |
| Área   | Modelagem de Dados                |
| Data   | 2026-06-15                        |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE segue o GHG Protocol, que organiza as emissões em **escopos** (1, 2 e 3) e, dentro de cada escopo, em **categorias** de emissão. Sem uma modelagem padronizada dessa classificação:

- Indicadores e fatores de emissão não teriam uma raiz de classificação consistente.
- Relatórios e consolidações por escopo/categoria seriam inviáveis ou inconsistentes.
- Não haveria garantia de unicidade dos códigos usados em integrações e relatórios.

### 1.2 Solução

Modelar duas tabelas de classificação que servem de base para fatores de emissão e indicadores:

- `scope` — escopos de emissão do GHG Protocol (ex.: `1`, `2`, `3`).
- `category` — categorias de emissão, sempre vinculadas a um escopo.

## 2. Comportamento Esperado

### 2.1 Regras

- `scope.code` é único no sistema.
- `category.code` é único no sistema.
- Toda `category` pertence obrigatoriamente a um `scope` (`scope_id`, `RESTRICT`).
- A exclusão de um `scope` é bloqueada se existirem `category` vinculadas (verificação manual na API, mensagem em português).
- A exclusão de uma `category` é bloqueada se existirem `activity`, `emission_factor` ou `global_indicator` vinculados.

### 2.2 Fluxos Principais

1. CRUD de `scope`.
2. CRUD de `category`, informando o `scope_id`.
3. Listagem de categorias filtrada por `scope_id`.

### 2.3 Fluxos Alternativos e de Erro

- Excluir `scope` com categorias vinculadas → HTTP 409 com mensagem em português.
- Excluir `category` com atividades, fatores de emissão ou indicadores vinculados → HTTP 409.
- Código duplicado de `scope` ou `category` → erro de integridade.

## 3. Modelagem de Dados

### 3.1 Tabela `scope`

| Coluna | Tipo | Nullable | Constraints | Descrição |
|--------|------|----------|-------------|-----------|
| `id` | `Integer` | Não | PK | Identificador único. |
| `code` | `String` | Não | Único | Código do escopo (ex.: `1`). |
| `name` | `String` | Não | — | Nome do escopo. |

**Relacionamentos:**

- `categories`: 1:N para `category`.
- `emission_factors`: 1:N para `emission_factor`.
- `global_indicators`: 1:N para `global_indicator`.

### 3.2 Tabela `category`

| Coluna | Tipo | Nullable | Constraints | Descrição |
|--------|------|----------|-------------|-----------|
| `id` | `Integer` | Não | PK | Identificador único. |
| `scope_id` | `Integer` | Não | FK → `scope.id`, `RESTRICT` | Escopo ao qual a categoria pertence. |
| `code` | `String` | Não | Único | Código da categoria (ex.: `E1-CAT01`). |
| `name` | `String` | Não | — | Nome da categoria. |
| `description` | `String` | Sim | — | Descrição opcional. |

**Relacionamentos:**

- `scope`: N:1 para `scope`.
- `activities`: 1:N para `activity`.
- `emission_factors`: 1:N para `emission_factor`.
- `global_indicators`: 1:N para `global_indicator`.

## 4. API / Interface

### 4.1 Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/scopes` | Lista todos os escopos. |
| GET | `/scopes/{id}` | Retorna um escopo. |
| POST | `/scopes` | Cria um escopo. |
| PUT | `/scopes/{id}` | Atualiza um escopo. |
| DELETE | `/scopes/{id}` | Remove um escopo. |
| GET | `/categories` | Lista categorias, com filtro opcional `scope_id`. |
| GET | `/categories/{id}` | Retorna uma categoria. |
| POST | `/categories` | Cria uma categoria. |
| PUT | `/categories/{id}` | Atualiza uma categoria. |
| DELETE | `/categories/{id}` | Remove uma categoria. |

### 4.2 Schemas

```python
class ScopeBase(OrmBase):
    code: str
    name: str

class ScopeResponse(ScopeBase):
    id: int

class CategoryBase(OrmBase):
    scope_id: int
    code: str
    name: str
    description: str | None = None

class CategoryResponse(CategoryBase):
    id: int
```

### 4.3 Interface (Frontend)

- **Escopos:** tela de listagem com ordenação, cadastro individual, edição inline, edição em lote e exclusão.
- **Categorias:** tela análoga à de escopos, com seleção obrigatória do escopo e filtro de listagem por `scope_id`.

## 5. Indicações de Testes

- CRUD de `scope` e `category`.
- Filtro de listagem de categorias por `scope_id`.
- Bloqueio de exclusão de `scope` com categorias vinculadas.
- Bloqueio de exclusão de `category` com atividades, fatores de emissão ou indicadores vinculados.
- Código duplicado de `scope` e `category` → erro de integridade.
- Tentativa de criar `category` sem `scope_id` → erro de validação/integridade.

## 6. Critérios de Aceitação

- [ ] As tabelas `scope` e `category` existem com colunas, constraints e relacionamentos descritos.
- [ ] Os endpoints de CRUD estão funcionais.
- [ ] A categoria sempre referencia um escopo válido.
- [ ] As regras de bloqueio de exclusão respeitam a integridade referencial e retornam mensagens em português.
- [ ] O frontend permite gerenciar escopos e categorias com as operações descritas.

## 7. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md) — convenções e glossário.
- [SDD-003 — Modelagem de Atividades e Tecnologias](./SDD-003-modelagem-atividades-tecnologias.md) — `activity` referencia `category`.
- [SDD-007 — Modelagem de Fatores de Emissão](./SDD-007-modelagem-fatores-emissao.md) — `emission_factor` referencia `scope` e `category`.
- [SDD-008 — Modelagem de Indicadores](./SDD-008-modelagem-indicadores.md) — `global_indicator` referencia `scope` e `category`.
- [SDD-101 — RF Cadastro de Escopos e Categorias](./SDD-101-rf-cadastro-escopos-categorias.md) — requisitos funcionais do cadastro.

## 8. Decisões de Design

- **Classificação em duas tabelas:** separar `scope` e `category` reflete o GHG Protocol e permite consolidação por escopo.
- **`RESTRICT` em `category.scope_id`:** garante que nenhuma categoria fique órfã de escopo.
- **Bloqueio de exclusão na API:** mesmo com `RESTRICT` no banco, a aplicação verifica dependências e retorna mensagens em português.
- **`code` único em escopo e categoria:** garante identificadores canônicos para relatórios e integrações.

## 9. Exemplos

### 9.1 Criar escopo

```json
POST /scopes
{
  "code": "1",
  "name": "Escopo 1 — Emissões Diretas"
}
```

### 9.2 Criar categoria

```json
POST /categories
{
  "scope_id": 1,
  "code": "E1-CAT01",
  "name": "Combustão Estacionária",
  "description": "Emissões de combustão em equipamentos fixos."
}
```

### 9.3 Erro de exclusão bloqueada

```json
DELETE /scopes/1
HTTP 409
{
  "detail": "Não é possível excluir 'Escopo 1 — Emissões Diretas': possui categorias (2 registro(s): \"Combustão Estacionária\", \"Combustão Móvel\") vinculado(s). Remova ou reatribua antes de excluir."
}
```

## 10. Histórico de Revisões

| Versão | Data | Autor | Descrição |
|--------|------|-------|-----------|
| 1.0 | 2026-06-15 | Equipe SDD | Criação inicial: modelagem de escopos e categorias. |
