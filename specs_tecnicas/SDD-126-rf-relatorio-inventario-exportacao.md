# SDD-126 — RF: Relatório de Inventário e Exportação

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-126 |
| Título | RF: Relatório de Inventário e Exportação |
| Versão | 1.2 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O objetivo final do sistema é produzir o **inventário de emissões de GEE** consolidado e auditável. Os dashboards (SDD-124) e a visualização de resultados (SDD-114) apoiam a operação, mas não entregam o **relatório consolidado oficial** que é, na prática, o produto do inventário:

- Não há uma consolidação formal por escopo, categoria, BU e ano, em CO₂e, pronta para divulgação interna e auditoria externa.
- Não é possível exportar o inventário em formato tabular (Excel/CSV) nem em formato de relatório (PDF) para anexar a relatórios de sustentabilidade.
- Não há um "congelamento" do inventário de um ano fechado para servir de versão oficial citável.

### 1.2 Solução

Disponibilizar um módulo de **Relatório de Inventário e Exportação** que consolida os `EmissionResult` dos registros calculados em visões agregadas (por escopo, categoria, BU, gás e período), permite filtrar e exportar (CSV/Excel/PDF) e gerar a versão consolidada de um ano fechado. O relatório é **somente leitura** e derivado dos dados existentes; não altera registros.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- O inventário considera **apenas registros aprovados** (`validated` ou `calculated`) com `emission_result` calculado.
- Consolidação disponível nas dimensões: **escopo**, **categoria**, **unidade de negócio**, **país** (derivado da BU), **classificação florestal/não florestal** (derivada do Indicador Geral, `is_forest`), **gás** e **período** (ano/mês), com total em **tCO₂e** e também por gás.
- A consolidação separa **CO₂e total** e, opcionalmente, a contribuição **WTT** (quando o indicador tem `is_wtt = 1`).
- O relatório respeita o escopo de acesso do usuário: `admin_geral` e `auditor` (BUs autorizadas) veem tudo; `admin_local` e usuários locais veem apenas suas BUs.
- **Versão consolidada anual:** ao fechar/travar um ano (SDD-017/SDD-122), o sistema permite **gerar e arquivar** uma versão consolidada do inventário do ano (snapshot dos totais), que passa a ser a versão oficial citável daquele ano. A geração registra responsável e data (auditoria — SDD-120).
- Exportações disponíveis: **CSV** e **Excel** (dados tabulares) e **PDF** (relatório formatado com sumário por escopo/BU). Toda exportação registra um evento de auditoria.

### 2.2 Fluxos Principais

#### Consultar o inventário consolidado
1. O usuário acessa "Relatório de Inventário".
2. Seleciona ano (e, opcionalmente, mês, BU, escopo, categoria, gás).
3. O sistema agrega os `EmissionResult` dos registros aprovados e exibe totais por dimensão.

#### Exportar
1. O usuário aplica os filtros desejados.
2. Escolhe o formato (CSV, Excel ou PDF).
3. O sistema gera o arquivo respeitando o escopo de acesso e registra a exportação na auditoria.

#### Gerar versão consolidada anual
1. Após o fechamento/trava do ano, um administrador aciona "Gerar inventário consolidado do ano".
2. O sistema calcula os totais finais e arquiva o snapshot (com responsável e data).
3. A versão arquivada fica disponível para consulta e exportação como inventário oficial do ano.

### 2.3 Fluxos Alternativos e de Erro

- Ano/período sem registros calculados → relatório com totais zero e aviso.
- Usuário sem acesso à BU solicitada → 403 (ou recorte automático às BUs permitidas).
- Tentar gerar versão consolidada de ano ainda `open` → 409 (exige ano `closed`/`locked`).
- Formato de exportação não suportado → 422.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /inventory-report` | Retorna a consolidação. Filtros: `year`, `month`, `business_unit_id`, `country`, `is_forest`, `scope_id`, `category_id`, `gas_id`, `group_by` (lista de dimensões; `country` e `is_forest` derivam, respectivamente, da BU e do Indicador Geral). |
| `GET /inventory-report/export` | Exporta a consolidação. Parâmetro `format` (`csv`, `xlsx`, `pdf`) + mesmos filtros. |
| `POST /inventory-report/annual/{year}/consolidate` | Gera e arquiva a versão consolidada do ano (ano `closed`/`locked`). |
| `GET /inventory-report/annual` | Lista versões consolidadas arquivadas. Filtro: `year`. |
| `GET /inventory-report/annual/{year}` | Retorna a versão consolidada arquivada de um ano. |

### 3.2 Telas

- **Relatório de Inventário:** filtros (ano, mês, BU, país, escopo, categoria, gás), tabela consolidada com totais por dimensão, gráfico de composição por escopo/categoria, e botões de exportação (CSV/Excel/PDF).
- **Inventário Anual Consolidado:** lista de anos com versão arquivada, data e responsável; visualização e exportação da versão oficial.

### 3.3 Schemas

#### InventoryReportResponse

```json
{
  "filters": { "year": 2025, "business_unit_id": null },
  "total_co2e": 12500.75,
  "unit": "tCO2e",
  "by_scope": [
    { "scope_id": 1, "scope_name": "Escopo 1", "total_co2e": 8000.50 },
    { "scope_id": 2, "scope_name": "Escopo 2", "total_co2e": 4500.25 }
  ],
  "by_category": [
    { "category_id": 3, "category_name": "Combustão Estacionária", "total_co2e": 6000.00 }
  ],
  "by_business_unit": [
    { "business_unit_id": 5, "name": "Fábrica Norte", "total_co2e": 7000.00 }
  ],
  "by_country": [
    { "country": "BR", "total_co2e": 10500.00 },
    { "country": "US", "total_co2e": 2000.75 }
  ],
  "by_gas": [
    { "gas_id": 1, "gas_name": "CO₂", "total_co2e": 11800.00 }
  ]
}
```

#### AnnualInventory (versão arquivada)

```json
{
  "year": 2024,
  "status": "consolidated",
  "total_co2e": 11820.00,
  "generated_by": 8,
  "generated_at": "2026-02-01T10:00:00Z",
  "breakdown": { "by_scope": [], "by_business_unit": [] }
}
```

## 4. Indicações de Testes

- Consolidação considera apenas registros `validated`/`calculated` com resultado.
- Totais por escopo/categoria/BU/gás conferem com a soma dos `EmissionResult`.
- Filtro por BU/escopo recorta corretamente.
- `admin_local`/usuário local veem apenas suas BUs; `auditor` vê BUs autorizadas.
- Exportação CSV/Excel/PDF reflete os filtros e gera evento de auditoria.
- Gerar versão anual de ano `open` → 409; de ano `closed`/`locked` → sucesso e arquivamento.
- Ano sem dados → totais zero.

## 5. Critérios de Aceitação

- [ ] O inventário consolidado pode ser consultado por escopo, categoria, BU, gás e período, em tCO₂e.
- [ ] Apenas registros aprovados/calculados entram na consolidação.
- [ ] Exportação disponível em CSV, Excel e PDF, respeitando o acesso por BU.
- [ ] É possível gerar e arquivar a versão consolidada de um ano fechado, com responsável e data.
- [ ] Versões anuais arquivadas ficam disponíveis para consulta/exportação.
- [ ] Toda exportação e geração de versão é auditada.

## 6. Dependências

- [SDD-000 — Introdução e Modelo Canônico](./SDD-000-introducao.md)
- [SDD-009 — Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)
- [SDD-111 — Cálculo de Emissões](./SDD-111-rf-calculo-emissoes.md)
- [SDD-114 — Visualização de Resultados](./SDD-114-rf-visualizacao-resultados.md)
- [SDD-117 / SDD-011 — Acesso por BU e perfis](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-017 / SDD-122 — Períodos e Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md)
- [SDD-120 — Logs de Auditoria](./SDD-120-rf-logs-auditoria.md)
- [SDD-124 — Dashboards de Tarefas e Performance](./SDD-124-rf-dashboards-tarefas-performance.md)

## 7. Decisões de Design

- **Relatório derivado, somente leitura:** consolida `EmissionResult` sem duplicar dados; sempre coerente com o estado atual.
- **Versão anual arquivada:** o fechamento do ano gera um snapshot oficial citável, protegendo o número divulgado mesmo que cadastros mestre mudem depois.
- **Separação de dashboards:** SDD-124 é gerencial/operacional; esta SDD é o produto formal do inventário (consolidação + exportação).
- **Exportação auditável:** registrar exportações apoia conformidade e rastreabilidade.

## 8. Exemplos

### 8.1 Consolidação anual por escopo e BU

```http
GET /inventory-report?year=2025&group_by=scope,business_unit
```

### 8.2 Exportar em Excel

```http
GET /inventory-report/export?year=2025&format=xlsx
```

### 8.3 Gerar inventário consolidado do ano

```http
POST /inventory-report/annual/2024/consolidate
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do relatório consolidado de inventário, exportação (CSV/Excel/PDF) e versão anual arquivada. |
| 1.1 | 2026-06-16 | Inclusão de **país** como dimensão de consolidação/filtro (derivada da BU). |
| 1.2 | 2026-06-16 | Inclusão da **classificação florestal/não florestal** (`is_forest`) como dimensão de consolidação/filtro (derivada do Indicador Geral). |
