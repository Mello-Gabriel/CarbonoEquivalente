# SDD-101 — RF: Cadastro de Escopos e Categorias

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-101 |
| Título | RF: Cadastro de Escopos e Categorias |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Escopos e categorias são a raiz da classificação do inventário (GHG Protocol). Sem um cadastro controlado:

- Indicadores e fatores de emissão não têm classificação consistente.
- Alterações indevidas (ex.: excluir um escopo em uso) corromperiam relatórios e cálculos.
- Não há rastro de quem alterou a base de classificação.

### 1.2 Solução

Disponibilizar a gestão (CRUD) de escopos e categorias, restrita a perfis administrativos, com bloqueio de exclusão quando houver dependências e registro de auditoria de todas as operações de escrita.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- Apenas usuários com perfil **administrador geral** podem criar, editar e excluir escopos e categorias. **Auditores** e demais perfis têm acesso somente de leitura.
- `scope.code` e `category.code` são únicos; tentativa de duplicar retorna erro.
- Toda categoria pertence a um escopo existente.
- A exclusão de um escopo é bloqueada se houver categorias vinculadas.
- A exclusão de uma categoria é bloqueada se houver atividades, fatores de emissão ou indicadores vinculados.
- Mensagens de exclusão bloqueada são exibidas em português, listando amostra das dependências.
- Toda criação, edição e exclusão gera evento de auditoria (SDD-015).

### 2.2 Fluxos Principais

#### Fluxo 1 — Cadastrar escopo
1. O administrador acessa a tela de Escopos.
2. Informa `code` e `name`.
3. O sistema valida unicidade do código e persiste.
4. O sistema registra evento de auditoria.

#### Fluxo 2 — Cadastrar categoria
1. O administrador acessa a tela de Categorias.
2. Seleciona o escopo e informa `code`, `name` e `description`.
3. O sistema valida e persiste.
4. O sistema registra evento de auditoria.

#### Fluxo 3 — Excluir
1. O administrador solicita a exclusão.
2. O sistema verifica dependências.
3. Se houver, retorna 409 com mensagem; caso contrário, exclui e audita.

### 2.3 Fluxos Alternativos e de Erro

- Código duplicado de escopo/categoria → 409/400.
- Excluir escopo com categorias → 409.
- Excluir categoria com atividades/fatores/indicadores → 409.
- Escopo/categoria inexistente → 404.
- Usuário sem permissão tenta escrever → 403.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/scopes` | GET | Lista escopos. |
| `/scopes/{id}` | GET | Retorna um escopo. |
| `/scopes` | POST | Cria escopo (admin). |
| `/scopes/{id}` | PUT | Atualiza escopo (admin). |
| `/scopes/{id}` | DELETE | Remove escopo (admin). |
| `/categories` | GET | Lista categorias (filtro `scope_id`). |
| `/categories/{id}` | GET | Retorna uma categoria. |
| `/categories` | POST | Cria categoria (admin). |
| `/categories/{id}` | PUT | Atualiza categoria (admin). |
| `/categories/{id}` | DELETE | Remove categoria (admin). |

### 3.2 Telas

- **Configuração > Classificação > Escopos:** grade com código, nome e ações; formulário de criação/edição.
- **Configuração > Classificação > Categorias:** grade com escopo, código, nome, descrição; filtro por escopo; formulário com seleção de escopo.
- Ações de escrita visíveis apenas para perfis administrativos; ordenação por coluna e mensagens de erro em modal.

### 3.3 Schemas

- `ScopeBase`: `code`, `name`. `ScopeResponse`: + `id`.
- `CategoryBase`: `scope_id`, `code`, `name`, `description`. `CategoryResponse`: + `id`.

## 4. Indicações de Testes

- Criar/editar/listar/excluir escopo e categoria.
- Filtro de categorias por `scope_id`.
- Código duplicado → erro.
- Excluir escopo com categorias → 409; excluir categoria com dependências → 409.
- Usuário sem permissão → 403.
- Cada escrita gera evento de auditoria.

## 5. Critérios de Aceitação

- [ ] CRUD de escopos e categorias disponível para perfis administrativos.
- [ ] Demais perfis têm apenas leitura.
- [ ] Unicidade de código aplicada.
- [ ] Exclusão bloqueada com dependências, com mensagem em português.
- [ ] Operações de escrita auditadas.

## 6. Dependências

- [SDD-001 — Modelagem de Escopos e Categorias](./SDD-001-modelagem-escopos-categorias.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Restrição a administradores:** a base de classificação afeta todo o inventário; sua escrita é centralizada em perfis administrativos.
- **Bloqueio por dependência com mensagem amigável:** evita exclusões que invalidariam indicadores/fatores e orienta a correção.
- **Auditoria obrigatória:** garante rastreabilidade exigida em inventários de GEE.

## 8. Exemplos

### 8.1 Criar categoria

```http
POST /categories
Content-Type: application/json

{
  "scope_id": 1,
  "code": "E1-COMB-EST",
  "name": "Combustão Estacionária",
  "description": "Emissões de combustão em equipamentos fixos."
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do cadastro de escopos e categorias com governança e auditoria. |
