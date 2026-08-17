# SDD-103 — RF: Cadastro de Atividades

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-103 |
| Título | RF: Cadastro de Atividades |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

As atividades conectam uma área operacional a uma categoria de emissão e servem de base para os indicadores. Sem um cadastro controlado, indicadores ficariam sem contexto operacional e a unicidade de códigos por área não seria garantida.

### 1.2 Solução

Disponibilizar a gestão (CRUD) de atividades, vinculadas a uma área e a uma categoria, restrita a perfis administrativos, com bloqueio de exclusão por dependência e auditoria.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- Apenas o **administrador geral** cria/edita/exclui atividades; demais perfis têm leitura.
- Toda atividade referencia uma `area` e uma `category` existentes.
- A combinação (`area_id`, `code`) é única.
- A exclusão é bloqueada se existirem indicadores vinculados → 409.
- Operações de escrita geram evento de auditoria (SDD-015).

### 2.2 Fluxos Principais

1. O administrador acessa a tela de Atividades e seleciona a área.
2. Informa `code`, `name`, `description` e a `category`.
3. O sistema valida unicidade por área e persiste; audita.

### 2.3 Fluxos Alternativos e de Erro

- Atividade duplicada por (`area_id`, `code`) → 409/400.
- Excluir atividade com indicadores → 409.
- Área/categoria/atividade inexistente → 404; sem permissão → 403.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/activities` | GET | Lista atividades (filtro `area_id`). |
| `/activities/{id}` | GET | Retorna uma atividade. |
| `/activities` | POST | Cria atividade (admin). |
| `/activities/{id}` | PUT | Atualiza atividade (admin). |
| `/activities/{id}` | DELETE | Remove atividade (admin). |

### 3.2 Telas

- **Configuração > Classificação > Atividades:** grade com área, categoria, código, nome; filtro por área; formulário com seleção de área e categoria; ordenação e modal de erro.

### 3.3 Schemas

- `ActivityBase`: `area_id`, `category_id`, `code`, `name`, `description?`. `ActivityResponse`: + `id`.

## 4. Indicações de Testes

- CRUD de atividade; filtro por `area_id`.
- Unicidade de (`area_id`, `code`).
- Excluir atividade com indicadores → 409.
- Sem permissão → 403; cada escrita gera auditoria.

## 5. Critérios de Aceitação

- [ ] CRUD de atividades disponível para o administrador geral; demais com leitura.
- [ ] Atividade referencia área e categoria válidas.
- [ ] Unicidade por área aplicada.
- [ ] Exclusão bloqueada com indicadores; operações auditadas.

## 6. Dependências

- [SDD-003 — Modelagem de Atividades e Tecnologias](./SDD-003-modelagem-atividades-tecnologias.md)
- [SDD-001 — Modelagem de Escopos e Categorias](./SDD-001-modelagem-escopos-categorias.md)
- [SDD-002 — Modelagem de Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Atividade na interseção área × categoria:** posiciona a operação na estrutura organizacional e na classificação de emissões simultaneamente.
- **Unicidade por área:** permite reutilizar códigos de atividade entre áreas distintas.

## 8. Exemplos

### 8.1 Criar atividade

```http
POST /activities
Content-Type: application/json

{
  "area_id": 1,
  "category_id": 1,
  "code": "ATV-CALDEIRA",
  "name": "Operação de caldeira",
  "description": "Geração de vapor."
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do cadastro de atividades com governança e auditoria. |
