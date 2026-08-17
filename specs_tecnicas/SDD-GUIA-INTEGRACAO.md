# SDD-GUIA-INTEGRACAO — Guia de Integração e Manutenção das Especificações SDD

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-GUIA-INTEGRACAO |
| Título | Guia de Integração e Manutenção das Especificações SDD |
| Versão | 1.5 |
| Status | Aprovado |
| Data | 2026-06-16 |

## 1. Propósito

Este guia documenta:

- A estrutura e numeração das SDDs.
- As dependências entre especificações.
- As regras de versionamento.
- O fluxo de manutenção quando uma SDD é alterada.

## 2. Estrutura de Numeração

| Faixa | Uso |
|-------|-----|
| SDD-000 | Introdução, glossário e convenções |
| SDD-001 a SDD-099 | Modelagem de dados |
| SDD-100 em diante | Requisitos funcionais |

## 3. Navegação por Área

### Modelagem de Dados

| SDD | Entidades Principais | Descrição |
|-----|----------------------|-----------|
| [SDD-001](./SDD-001-modelagem-escopos-categorias.md) | `scope`, `category` | Escopos e categorias de emissão. |
| [SDD-002](./SDD-002-modelagem-unidades-negocio-areas.md) | `bu_type`, `business_unit`, `area`, `area_business_unit` | Unidades de negócio, áreas e associações. |
| [SDD-003](./SDD-003-modelagem-atividades-tecnologias.md) | `activity`, `technology` | Atividades e tecnologias. |
| [SDD-004](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md) | `equipment_type`, `equipment`, `fuel` | Equipamentos, tipos e combustíveis. |
| [SDD-005](./SDD-005-modelagem-conversoes-unidade.md) | `unit_conversion` | Conversões de unidade. |
| [SDD-006](./SDD-006-modelagem-gases-gwp.md) | `gas_definition`, `gwp` | Gases e potencial de aquecimento global. |
| [SDD-007](./SDD-007-modelagem-fatores-emissao.md) | `emission_factor_category`, `emission_factor`, `emission_factor_gas` | Fatores de emissão. |
| [SDD-008](./SDD-008-modelagem-indicadores.md) | `global_indicator`, `local_indicator`, `global_indicator_default_emission_factor`, `local_indicator_emission_factor` | Indicadores, instâncias e fatores (padrão do molde + override). |
| [SDD-009](./SDD-009-modelagem-registros-resultados.md) | `emission_record`, `emission_result` | Registros de consumo e resultados de emissão. |
| [SDD-010](./SDD-010-modelagem-views-auditoria.md) | Views | Auditoria, tarefas, evidências e status. |
| [SDD-011](./SDD-011-modelagem-usuarios-perfis-autenticacao.md) | `user`, `role`, `permission`, `user_role`, `user_business_unit` | Usuários, perfis e autenticação. |
| [SDD-012](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md) | `user_local_indicator` (referencia `user_business_unit` da SDD-011) | Associação de usuários a indicadores locais (preenchedor/validador). |
| [SDD-013](./SDD-013-modelagem-tarefas-preenchimento-validacao.md) | `task` | Tarefas de preenchimento e validação. |
| [SDD-014](./SDD-014-modelagem-evidencias.md) | `evidence` | Evidências e anexos. |
| [SDD-015](./SDD-015-modelagem-logs-auditoria.md) | `audit_event`, `audit_trail` | Logs de auditoria. |
| [SDD-016](./SDD-016-modelagem-registros-automaticos-integracao-dw.md) | `automated_data_source`, `automated_record_import` | Registros automáticos e integração DW. |
| [SDD-017](./SDD-017-modelagem-periodos-fechamento-anual.md) | `reporting_period`, `annual_closure` | Períodos e fechamento anual. |
| [SDD-018](./SDD-018-modelagem-notificacoes-email.md) | `notification_template`, `notification_queue` | Notificações por e-mail. |

### Requisitos Funcionais

| SDD | Escopo | Endpoints/Telas Principais |
|-----|--------|----------------------------|
| [SDD-101](./SDD-101-rf-cadastro-escopos-categorias.md) | Cadastro de escopos e categorias | `/scopes`, `/categories` |
| [SDD-102](./SDD-102-rf-cadastro-unidades-negocio-areas.md) | Cadastro de BUs, áreas e tipos | `/bu-types`, `/business-units`, `/areas` |
| [SDD-103](./SDD-103-rf-cadastro-atividades.md) | Cadastro de atividades | `/activities` |
| [SDD-104](./SDD-104-rf-cadastro-tecnologias-equipamentos-tipos.md) | Cadastro de tecnologias, equipamentos e tipos | `/technologies`, `/equipment-types`, `/equipment` |
| [SDD-105](./SDD-105-rf-cadastro-combustiveis-conversoes.md) | Cadastro de combustíveis e conversões | `/fuels` |
| [SDD-106](./SDD-106-rf-cadastro-gases-gwp.md) | Cadastro de gases e GWP | `/gas-definitions`, `/gwp` |
| [SDD-107](./SDD-107-rf-cadastro-fatores-emissao.md) | Cadastro de fatores de emissão | `/factors` |
| [SDD-108](./SDD-108-rf-gestao-indicadores.md) | Gestão, deploy e associação de usuários a indicadores | `/global-indicators`, `/local-indicators`, `/global-indicators/{id}/deploy` |
| [SDD-109](./SDD-109-rf-associacao-fatores-indicadores.md) | Fator padrão e override | `/global-indicator-default-factors`, `/local-indicator-emission-factors` |
| [SDD-110](./SDD-110-rf-lancamento-consumo.md) | Lançamento de consumo e workflow | `/records` |
| [SDD-111](./SDD-111-rf-calculo-emissoes.md) | Cálculo de emissões | `/emission-records/{id}/calculate` |
| [SDD-112](./SDD-112-rf-alertas-auditoria.md) | Alertas de auditoria | `/alerts` |
| [SDD-113](./SDD-113-rf-entrada-lote.md) | Entrada em lote | `/records/batch` |
| [SDD-114](./SDD-114-rf-visualizacao-resultados.md) | Visualização de resultados | `/records`, `/dashboards/performance` |
| [SDD-115](./SDD-115-rf-autenticacao-login-entra-id.md) | Autenticação | `/auth/login`, `/auth/callback` |
| [SDD-116](./SDD-116-rf-gestao-usuarios-perfis.md) | Gestão de usuários | `/users`, `/roles` |
| [SDD-117](./SDD-117-rf-associacao-usuarios-unidades-indicadores.md) | Associação de usuários | `/users/{id}/business-units`, `/local-indicators/{id}/assignments` |
| [SDD-118](./SDD-118-rf-tarefas-preenchimento-validacao.md) | Tarefas | `/tasks` |
| [SDD-119](./SDD-119-rf-evidencias.md) | Evidências | `/evidences`, `/records/{id}/evidences` |
| [SDD-120](./SDD-120-rf-logs-auditoria.md) | Logs | `/audit-logs` |
| [SDD-121](./SDD-121-rf-registros-automaticos-dw-bigquery.md) | Registros automáticos | `/automated-data-sources`, `/automated-imports` |
| [SDD-122](./SDD-122-rf-periodos-fechamento-anual.md) | Períodos | `/reporting-periods`, `/annual-closures` |
| [SDD-123](./SDD-123-rf-notificacoes-email.md) | Notificações | `/notification-templates`, `/notification-queue` |
| [SDD-124](./SDD-124-rf-dashboards-tarefas-performance.md) | Dashboards | `/dashboards/tasks`, `/dashboards/performance` |
| [SDD-125](./SDD-125-rf-alertas-qualidade-dados-evidencias.md) | Alertas de qualidade | `/alerts/quality` |
| [SDD-126](./SDD-126-rf-relatorio-inventario-exportacao.md) | Relatório de inventário e exportação | `/inventory-report` |

## 4. Matriz de Dependências

A tabela abaixo indica, para cada SDD, quais outras SDDs devem estar estáveis antes que ela seja implementada.

| SDD | Dependências Diretas |
|-----|----------------------|
| SDD-001 | SDD-000 |
| SDD-002 | SDD-000 |
| SDD-003 | SDD-000, SDD-002 |
| SDD-004 | SDD-000, SDD-003 |
| SDD-005 | SDD-000, SDD-004 |
| SDD-006 | SDD-000 |
| SDD-007 | SDD-000, SDD-001, SDD-003, SDD-004, SDD-006 |
| SDD-008 | SDD-000, SDD-001, SDD-002, SDD-003, SDD-004, SDD-007, SDD-011, SDD-012 |
| SDD-009 | SDD-000, SDD-008, SDD-011, SDD-013, SDD-014, SDD-015, SDD-017 |
| SDD-010 | SDD-000, SDD-002, SDD-008, SDD-009, SDD-011, SDD-012, SDD-013, SDD-014, SDD-015, SDD-017 |
| SDD-011 | SDD-000, SDD-002 |
| SDD-012 | SDD-000, SDD-002, SDD-008, SDD-011 |
| SDD-013 | SDD-000, SDD-008, SDD-009, SDD-011, SDD-012, SDD-017 |
| SDD-014 | SDD-000, SDD-008, SDD-009 |
| SDD-015 | SDD-000, SDD-011 |
| SDD-016 | SDD-000, SDD-008, SDD-009 |
| SDD-017 | SDD-000, SDD-009 |
| SDD-018 | SDD-000, SDD-011, SDD-013 |
| SDD-101 | SDD-001 |
| SDD-102 | SDD-002 |
| SDD-103 | SDD-003 |
| SDD-104 | SDD-004 |
| SDD-105 | SDD-005 |
| SDD-106 | SDD-006 |
| SDD-107 | SDD-007 |
| SDD-108 | SDD-008, SDD-009, SDD-011, SDD-012, SDD-013, SDD-014, SDD-015, SDD-017, SDD-018, SDD-118 |
| SDD-109 | SDD-007, SDD-008 |
| SDD-110 | SDD-008, SDD-009, SDD-011, SDD-012, SDD-013, SDD-014, SDD-015, SDD-017, SDD-018 |
| SDD-111 | SDD-007, SDD-008, SDD-009, SDD-010, SDD-011, SDD-013, SDD-017 |
| SDD-112 | SDD-010 |
| SDD-113 | SDD-009, SDD-110 |
| SDD-114 | SDD-009, SDD-111 |
| SDD-115 | SDD-011 |
| SDD-116 | SDD-011 |
| SDD-117 | SDD-011, SDD-012 |
| SDD-118 | SDD-011, SDD-012, SDD-013, SDD-017, SDD-018 |
| SDD-119 | SDD-009, SDD-014 |
| SDD-120 | SDD-015 |
| SDD-121 | SDD-009, SDD-016, SDD-017 |
| SDD-122 | SDD-009, SDD-017 |
| SDD-123 | SDD-011, SDD-013, SDD-018 |
| SDD-124 | SDD-009, SDD-011, SDD-013, SDD-111 |
| SDD-125 | SDD-009, SDD-010, SDD-014, SDD-016 |
| SDD-126 | SDD-009, SDD-011, SDD-111, SDD-017 |

## 5. Regras de Versionamento

Toda SDD deve ter sua versão atualizada quando ocorrer qualquer uma das situações abaixo:

| Tipo de Mudança | Exemplos | Incremento |
|-----------------|----------|------------|
| Major | Mudança de modelo, quebra de contrato de API, alteração de regra de negócio | X.0 → (X+1).0 |
| Minor | Nova funcionalidade, novo endpoint, novo campo opcional | X.Y → X.(Y+1) |
| Patch | Correção textual, exemplos, formatação | X.Y.Z → X.Y.(Z+1) |

A data da revisão também deve ser atualizada.

## 6. Fluxo de Manutenção

Quando uma SDD for alterada:

1. Atualize a versão e a data da SDD modificada.
2. Verifique a matriz de dependências acima.
3. Revise as SDDs dependentes para verificar se precisam de ajustes.
4. Atualize o `README.md` se houver mudança de título, ID ou arquivo.
5. Atualize o histórico de revisões da SDD modificada.

## 7. Links Rápidos

- [SDD-000](./SDD-000-introducao.md) — Introdução
- [SDD-008](./SDD-008-modelagem-indicadores.md) — Indicadores
- [SDD-009](./SDD-009-modelagem-registros-resultados.md) — Registros
- [SDD-110](./SDD-110-rf-lancamento-consumo.md) — Lançamento e Workflow
- [SDD-111](./SDD-111-rf-calculo-emissoes.md) — Cálculo
- [SDD-118](./SDD-118-rf-tarefas-preenchimento-validacao.md) — Tarefas

## 8. Histórico de Revisões

| Versão | Data | Autor | Descrição |
|--------|------|-------|-----------|
| 1.0 | 2026-06-15 | Equipe SDD | Criação inicial do guia de integração. |
| 1.1 | 2026-06-15 | Revisão de modelagem | Atualização das descrições de SDD-008, SDD-108 e SDD-109 para refletir deploy em lote, fator padrão do molde e herança de fatores. |
| 1.2 | 2026-06-15 | Expansão de governança | Inclusão das SDDs de usuários, tarefas, evidências, logs, DW, períodos, notificações e dashboards. |
| 1.3 | 2026-06-15 | Cobertura de gaps de especificação | Criação dos arquivos antes apenas referenciados: modelagem SDD-001, SDD-003 a SDD-007; e RF SDD-101 a SDD-107, SDD-109, SDD-112, SDD-113 e SDD-114 (CRUDs de cadastro, associação de fatores, alertas de consistência, entrada em lote e visualização de resultados). |
| 1.5 | 2026-06-16 | Renomeação dos indicadores | `indicator`→`global_indicator` (front "Indicador Geral") e `indicator2`→`local_indicator` (front "Indicador Local"), com derivados, endpoints e views, em todas as SDDs. Organização em `specs_tecnicas/` + `specs_gerenciais/`. Coluna `country` (país) obrigatória em BU. |
| 1.4 | 2026-06-15 | Harmonização e validação cruzada | Criação da SDD-000 (modelo canônico + resolução de conflitos); unificação da associação `user_local_indicator` (descontinuada `local_indicator_assignment`); `user`/`user_business_unit` na SDD-011 e `reporting_period` na SDD-017 como donas únicas; alinhamento do `emission_record` (SDD-110 → SDD-009) e do status `calculated`; `global_indicator_default_emission_factor` e `name` em `local_indicator` (SDD-008); validação de evidências na modelagem (SDD-014); FKs `*_by` para `user`; criação da SDD-126 (relatório/exportação) e dos gaps de logs para responsáveis e alertas DW. |
