# SDD-102 — RF: Cadastro de Unidades de Negócio e Áreas

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-102 |
| Título | RF: Cadastro de Unidades de Negócio e Áreas |
| Versão | 1.1 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

As emissões precisam ser atribuídas à estrutura organizacional real: tipos de unidade, unidades de negócio (BUs) com hierarquia e áreas operacionais. Sem um cadastro controlado:

- Não há consolidação por unidade nem atribuição clara de responsabilidade.
- A relação entre áreas e unidades (uma área pode atender várias BUs) fica ambígua.
- Exclusões indevidas quebram indicadores locais e atividades.

### 1.2 Solução

Disponibilizar a gestão (CRUD) de tipos de BU, unidades de negócio (com hierarquia pai/filho) e áreas (associadas a uma ou mais BUs), restrita a perfis administrativos, com bloqueio de exclusão por dependência e auditoria.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- Apenas o **administrador geral** cria/edita/exclui tipos de BU, BUs e áreas. Demais perfis têm leitura conforme seu acesso por BU.
- `bu_type.code`, `business_unit.code` e `area.code` são únicos.
- `business_unit.type_id` e `business_unit.parent_id` são opcionais; a hierarquia é modelada por `parent_id` (auto-relacionamento).
- A área é associada a zero ou mais BUs (`business_unit_ids`); a associação é sincronizada no salvar (substitui o conjunto anterior).
- Exclusões bloqueadas:
  - `bu_type` com BUs vinculadas → 409.
  - `business_unit` com `LocalIndicator` vinculados → 409.
  - `area` com atividades vinculadas → 409.
- A exclusão de uma área remove primeiro seus vínculos com BUs; a exclusão de uma BU remove os vínculos `area_business_unit` (CASCADE).
- **`country` (país) é obrigatório** no cadastro de toda BU. Recomenda-se o código ISO 3166-1 alpha-2 (ex.: `BR`, `US`); a interface pode oferecer uma lista de países. O país apoia a consolidação por país e a escolha de fatores de emissão por localidade.
- Toda operação de escrita gera evento de auditoria (SDD-015).

### 2.2 Fluxos Principais

#### Fluxo 1 — Cadastrar tipo de BU
1. O administrador informa `code` e `name`.
2. O sistema valida unicidade e persiste; audita.

#### Fluxo 2 — Cadastrar unidade de negócio
1. O administrador informa `code`, `name`, **`country` (obrigatório)** e, opcionalmente, `type_id` e `parent_id`.
2. O sistema valida unicidade, a presença do país e a referência ao pai; persiste; audita.

#### Fluxo 3 — Cadastrar área com vínculos
1. O administrador informa `code`, `name`, `description` e a lista `business_unit_ids`.
2. O sistema persiste a área e sincroniza os vínculos `area_business_unit`; audita.

### 2.3 Fluxos Alternativos e de Erro

- Código duplicado em qualquer das três entidades → 409/400.
- Criar ou atualizar BU sem `country` → 422 (campo obrigatório).
- Excluir com dependências → 409 com mensagem em português.
- Atualizar área com `business_unit_ids` vazio → remove todos os vínculos.
- Entidade inexistente → 404; sem permissão → 403.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/bu-types` | GET/POST | Lista / cria tipos de BU. |
| `/bu-types/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove tipo. |
| `/business-units` | GET/POST | Lista (filtros `type_id`, `parent_id`) / cria BU. |
| `/business-units/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove BU. |
| `/areas` | GET/POST | Lista (filtro `business_unit_id`) / cria área com vínculos. |
| `/areas/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove área e vínculos. |

### 3.2 Telas

- **Configuração > Organização > Tipos de BU:** grade simples (código, nome).
- **Configuração > Organização > Unidades de Negócio:** grade com tipo, pai, código, nome e **país**; seleção de tipo, pai e país (lista de países) no formulário; visão hierárquica opcional. O campo país é obrigatório.
- **Configuração > Organização > Áreas:** grade com código, nome, descrição e BUs vinculadas; seleção múltipla de BUs.
- Ações de escrita restritas ao administrador geral; ordenação e modal de erro.

### 3.3 Schemas

- `BuTypeBase`: `code`, `name`.
- `BusinessUnitBase`: `type_id?`, `parent_id?`, `code`, `name`, `country` (obrigatório, ISO 3166-1 alpha-2 recomendado).
- `AreaBase`/`AreaResponse`: `code`, `name`, `description?`, `business_unit_ids: list[int]`.

## 4. Indicações de Testes

- CRUD das três entidades.
- Hierarquia de BU via `parent_id`; filtros `type_id`/`parent_id`.
- Associação N:M área↔BU: criar/atualizar/remover vínculos; filtro de áreas por `business_unit_id`.
- Excluir `bu_type` com BUs / `business_unit` com LocalIndicator / `area` com atividades → 409.
- Criar/atualizar BU sem `country` → 422; com `country` válido → sucesso.
- Atualizar área com lista vazia remove vínculos.
- Códigos duplicados → erro; sem permissão → 403.

## 5. Critérios de Aceitação

- [ ] CRUD de tipos de BU, BUs e áreas disponível para o administrador geral.
- [ ] O cadastro de BU exige o país (`country`); BU sem país é rejeitada.
- [ ] Hierarquia de BU suportada via `parent_id`.
- [ ] Áreas associam-se a múltiplas BUs, com sincronização no salvar.
- [ ] Exclusões respeitam bloqueios por dependência (mensagens em português).
- [ ] Operações de escrita auditadas.

## 6. Dependências

- [SDD-002 — Modelagem de Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Hierarquia por auto-relacionamento:** modela a árvore organizacional sem tabela extra.
- **Sincronização de vínculos área↔BU no salvar:** simplifica a atualização ao substituir o conjunto de vínculos.
- **Escrita restrita ao administrador geral:** a estrutura organizacional é base para acesso e consolidação, exigindo governança central.

## 8. Exemplos

### 8.1 Criar unidade de negócio com país

```http
POST /business-units
Content-Type: application/json

{
  "type_id": 1,
  "parent_id": null,
  "code": "BU-001",
  "name": "Fábrica Suzano - Limeira",
  "country": "BR"
}
```

### 8.2 Criar área com vínculos

```http
POST /areas
Content-Type: application/json

{
  "code": "AREA-001",
  "name": "Caldeira Principal",
  "description": "Área de geração de vapor",
  "business_unit_ids": [1, 2]
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do cadastro de tipos de BU, unidades de negócio e áreas com governança e auditoria. |
| 1.1 | 2026-06-16 | Inclusão do campo `country` (país) como obrigatório no cadastro de BU. |
