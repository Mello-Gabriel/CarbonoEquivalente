# SDD-107 — RF: Cadastro de Fatores de Emissão

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-107 |
| Título | RF: Cadastro de Fatores de Emissão |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O fator de emissão (FE) é o coração do cálculo: define quanto de cada gás é emitido por unidade de consumo, variando por escopo, categoria, tecnologia, combustível, unidade e período. Sem um cadastro controlado (incluindo os valores por gás), o cálculo fica inviável ou inconsistente, e não há rastro de quem manteve os fatores.

### 1.2 Solução

Disponibilizar a gestão (CRUD) de categorias de FE e de fatores de emissão — com os valores por gás cadastrados de forma aninhada e suporte a fatores mensais e anuais — restrita a perfis administrativos e ao mantenedor de dados acessórios, com auditoria.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- Apenas **administrador geral** e **mantenedor de dados acessórios** criam/editam/excluem categorias de FE e fatores; demais perfis têm leitura.
- `emission_factor_category.code` é único.
- `emission_factor.fe_id` é único; o fator referencia escopo, categoria, tecnologia, combustível e `indicator_unit`.
- A criação de um fator recebe a **lista de gases** (`gases`: `gas_id` + `value`) e persiste o fator com seus `emission_factor_gas`.
- `year` é obrigatório; `month` é opcional (mensal quando preenchido, anual quando nulo).
- A exclusão de um fator remove em cascata seus valores por gás; é bloqueada se o fator estiver referenciado por associações de indicador (`local_indicator_emission_factor`/`global_indicator_default_emission_factor`) ou por resultados (`emission_result`) → 409.
- A exclusão de uma categoria de FE é bloqueada se houver fatores vinculados → 409.
- Operações de escrita geram evento de auditoria (SDD-015).

### 2.2 Fluxos Principais

#### Fluxo 1 — Cadastrar categoria de FE
1. O usuário informa `code`, `name`, `description`; o sistema valida e persiste; audita.

#### Fluxo 2 — Cadastrar fator de emissão
1. O usuário informa `fe_id`, classificação (escopo, categoria, tecnologia, combustível), `indicator_unit`, `year`, `month?` e a lista de gases.
2. O sistema persiste o fator e os valores por gás; audita.

### 2.3 Fluxos Alternativos e de Erro

- `fe_id`/`code` duplicado → 409/400.
- Gás duplicado dentro do mesmo fator (`emission_factor_id`, `gas_id`) → erro.
- Excluir fator referenciado por associações/resultados → 409; excluir categoria de FE com fatores → 409.
- Entidade inexistente → 404; sem permissão → 403.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/emission-factor-categories` | GET/POST | Lista / cria categorias de FE. |
| `/emission-factor-categories/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove categoria de FE. |
| `/emission-factors` | GET | Lista fatores. Filtros: `scope_id`, `category_id`, `technology_id`, `fuel_id`, `year`. |
| `/emission-factors/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove fator (apaga gases; bloqueado se referenciado). |
| `/emission-factors` | POST | Cria fator com gases aninhados. |
| `/emission-factors/batch` | POST | Cria múltiplos fatores em lote (SDD-113). |

### 3.2 Telas

- **Configuração > Dados Acessórios > Categorias de FE:** grade simples.
- **Configuração > Dados Acessórios > Fatores de Emissão:** grade com `fe_id`, classificação, unidade, ano/mês; filtros encadeados; formulário com tabela de gases (gás + valor); importação em lote (colar planilha). Ordenação e modal de erro.

### 3.3 Schemas

- `EmissionFactorCategoryBase`: `code`, `name`, `description?`.
- `EmissionFactorBase`: `fe_id`, `emission_factor_category_id?`, `scope_id`, `category_id`, `technology_id`, `fuel_id`, `indicator_unit`, `year`, `month?`.
- `EmissionFactorCreate`: `EmissionFactorBase` + `gases: list[{gas_id, value}]`.

## 4. Indicações de Testes

- CRUD de categoria de FE e de fator.
- Criar fator com gases aninhados → fator e `emission_factor_gas` persistidos.
- Filtros de listagem; fator mensal vs anual.
- Excluir fator referenciado → 409; excluir categoria de FE com fatores → 409.
- Sem permissão → 403; escrita auditada.

## 5. Critérios de Aceitação

- [ ] CRUD de categorias de FE e fatores disponível para administrador geral e mantenedor de dados acessórios.
- [ ] A criação de fator aceita e persiste os valores por gás.
- [ ] Filtros e distinção mensal/anual disponíveis.
- [ ] Exclusões respeitam CASCADE (gases) e bloqueios; operações auditadas.

## 6. Dependências

- [SDD-007 — Modelagem de Fatores de Emissão](./SDD-007-modelagem-fatores-emissao.md)
- [SDD-006 — Modelagem de Gases e GWP](./SDD-006-modelagem-gases-gwp.md)
- [SDD-109 — RF: Associação de Fatores a Indicadores](./SDD-109-rf-associacao-fatores-indicadores.md)
- [SDD-113 — RF: Entrada de Dados em Lote](./SDD-113-rf-entrada-lote.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Valores por gás aninhados:** o fator é cadastrado com seus gases em uma única operação, refletindo a modelagem `emission_factor_gas`.
- **Fator mensal com fallback anual:** suporta fatores que variam ao longo do ano sem perder o padrão anual.
- **Bloqueio de exclusão para fatores em uso:** preserva a auditabilidade do cálculo.

## 8. Exemplos

### 8.1 Criar fator com gases

```http
POST /emission-factors
Content-Type: application/json

{
  "fe_id": "fe1.15.18.123.tCO2e.2025",
  "scope_id": 1,
  "category_id": 1,
  "technology_id": 1,
  "fuel_id": 1,
  "indicator_unit": "m3",
  "year": 2025,
  "gases": [ { "gas_id": 1, "value": 2.016 }, { "gas_id": 2, "value": 0.00012 } ]
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do cadastro de categorias de FE e fatores de emissão (com gases aninhados) e governança. |
