# Especificações SDD — Sistema de Inventário GEE

Este diretório contém as especificações de **Specification-Driven Development (SDD)** do Sistema de Inventário de Gases de Efeito Estufa (GEE).

## Estrutura

### Introdução e Diretrizes

| ID | Arquivo | Descrição |
|----|---------|-----------|
| SDD-000 | [SDD-000-introducao.md](./SDD-000-introducao.md) | Introdução, glossário, convenções e decisões transversais. |
| SDD-GUIA-INTEGRACAO | [SDD-GUIA-INTEGRACAO.md](./SDD-GUIA-INTEGRACAO.md) | Guia de integração, dependências e manutenção das SDDs. |

### Modelagem de Dados (SDD-001 a SDD-099)

| ID | Arquivo | Descrição |
|----|---------|-----------|
| SDD-001 | [SDD-001-modelagem-escopos-categorias.md](./SDD-001-modelagem-escopos-categorias.md) | Tabelas `scope` e `category`. |
| SDD-002 | [SDD-002-modelagem-unidades-negocio-areas.md](./SDD-002-modelagem-unidades-negocio-areas.md) | Tabelas `bu_type`, `business_unit`, `area` e `area_business_unit`. |
| SDD-003 | [SDD-003-modelagem-atividades-tecnologias.md](./SDD-003-modelagem-atividades-tecnologias.md) | Tabelas `activity` e `technology`. |
| SDD-004 | [SDD-004-modelagem-equipamentos-tipos-combustiveis.md](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md) | Tabelas `equipment_type`, `equipment` e `fuel`. |
| SDD-005 | [SDD-005-modelagem-conversoes-unidade.md](./SDD-005-modelagem-conversoes-unidade.md) | Tabela `unit_conversion`. |
| SDD-006 | [SDD-006-modelagem-gases-gwp.md](./SDD-006-modelagem-gases-gwp.md) | Tabelas `gas_definition` e `gwp`. |
| SDD-007 | [SDD-007-modelagem-fatores-emissao.md](./SDD-007-modelagem-fatores-emissao.md) | Tabelas `emission_factor_category`, `emission_factor` e `emission_factor_gas`. |
| SDD-008 | [SDD-008-modelagem-indicadores.md](./SDD-008-modelagem-indicadores.md) | Tabelas `global_indicator`, `local_indicator`, `global_indicator_default_emission_factor` e `local_indicator_emission_factor` (associação de usuários via `user_local_indicator`, SDD-012). |
| SDD-009 | [SDD-009-modelagem-registros-resultados.md](./SDD-009-modelagem-registros-resultados.md) | Tabelas `emission_record` e `emission_result`. |
| SDD-010 | [SDD-010-modelagem-views-auditoria.md](./SDD-010-modelagem-views-auditoria.md) | Views de auditoria, tarefas, evidências e status de preenchimento. |
| SDD-011 | [SDD-011-modelagem-usuarios-perfis-autenticacao.md](./SDD-011-modelagem-usuarios-perfis-autenticacao.md) | Tabelas `user`, `role`, `permission`, `user_role`, `user_business_unit`. |
| SDD-012 | [SDD-012-modelagem-associacoes-usuario-bu-indicator2.md](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md) | Associação `user_local_indicator` (preenchedor/validador); `user_business_unit` é definida na SDD-011. |
| SDD-013 | [SDD-013-modelagem-tarefas-preenchimento-validacao.md](./SDD-013-modelagem-tarefas-preenchimento-validacao.md) | Tabela `task`. |
| SDD-014 | [SDD-014-modelagem-evidencias.md](./SDD-014-modelagem-evidencias.md) | Tabela `evidence`. |
| SDD-015 | [SDD-015-modelagem-logs-auditoria.md](./SDD-015-modelagem-logs-auditoria.md) | Tabelas `audit_event` e `audit_trail`. |
| SDD-016 | [SDD-016-modelagem-registros-automaticos-integracao-dw.md](./SDD-016-modelagem-registros-automaticos-integracao-dw.md) | Tabelas `automated_data_source` e `automated_record_import`. |
| SDD-017 | [SDD-017-modelagem-periodos-fechamento-anual.md](./SDD-017-modelagem-periodos-fechamento-anual.md) | Tabelas `reporting_period` e `annual_closure`. |
| SDD-018 | [SDD-018-modelagem-notificacoes-email.md](./SDD-018-modelagem-notificacoes-email.md) | Tabelas `notification_template` e `notification_queue`. |

### Requisitos Funcionais (SDD-100 em diante)

| ID | Arquivo | Descrição |
|----|---------|-----------|
| SDD-101 | [SDD-101-rf-cadastro-escopos-categorias.md](./SDD-101-rf-cadastro-escopos-categorias.md) | CRUD de escopos e categorias. |
| SDD-102 | [SDD-102-rf-cadastro-unidades-negocio-areas.md](./SDD-102-rf-cadastro-unidades-negocio-areas.md) | CRUD de tipos de BU, BUs e áreas. |
| SDD-103 | [SDD-103-rf-cadastro-atividades.md](./SDD-103-rf-cadastro-atividades.md) | CRUD de atividades. |
| SDD-104 | [SDD-104-rf-cadastro-tecnologias-equipamentos-tipos.md](./SDD-104-rf-cadastro-tecnologias-equipamentos-tipos.md) | CRUD de tecnologias, tipos e equipamentos. |
| SDD-105 | [SDD-105-rf-cadastro-combustiveis-conversoes.md](./SDD-105-rf-cadastro-combustiveis-conversoes.md) | CRUD de combustíveis e conversões de unidade. |
| SDD-106 | [SDD-106-rf-cadastro-gases-gwp.md](./SDD-106-rf-cadastro-gases-gwp.md) | CRUD de gases e GWP. |
| SDD-107 | [SDD-107-rf-cadastro-fatores-emissao.md](./SDD-107-rf-cadastro-fatores-emissao.md) | CRUD de fatores de emissão. |
| SDD-108 | [SDD-108-rf-gestao-indicadores.md](./SDD-108-rf-gestao-indicadores.md) | Gestão, deploy e associação de usuários a indicadores e instâncias. |
| SDD-109 | [SDD-109-rf-associacao-fatores-indicadores.md](./SDD-109-rf-associacao-fatores-indicadores.md) | Fator padrão do molde e override por instância. |
| SDD-110 | [SDD-110-rf-lancamento-consumo.md](./SDD-110-rf-lancamento-consumo.md) | Lançamento de consumo e workflow de validação. |
| SDD-111 | [SDD-111-rf-calculo-emissoes.md](./SDD-111-rf-calculo-emissoes.md) | Cálculo de emissões. |
| SDD-112 | [SDD-112-rf-alertas-auditoria.md](./SDD-112-rf-alertas-auditoria.md) | Alertas de auditoria. |
| SDD-113 | [SDD-113-rf-entrada-lote.md](./SDD-113-rf-entrada-lote.md) | Entrada de dados em lote. |
| SDD-114 | [SDD-114-rf-visualizacao-resultados.md](./SDD-114-rf-visualizacao-resultados.md) | Visualização de resultados. |
| SDD-115 | [SDD-115-rf-autenticacao-login-entra-id.md](./SDD-115-rf-autenticacao-login-entra-id.md) | Autenticação e login via Microsoft Entra ID. |
| SDD-116 | [SDD-116-rf-gestao-usuarios-perfis.md](./SDD-116-rf-gestao-usuarios-perfis.md) | Gestão de usuários e perfis. |
| SDD-117 | [SDD-117-rf-associacao-usuarios-unidades-indicadores.md](./SDD-117-rf-associacao-usuarios-unidades-indicadores.md) | Associação de usuários a unidades e indicadores. |
| SDD-118 | [SDD-118-rf-tarefas-preenchimento-validacao.md](./SDD-118-rf-tarefas-preenchimento-validacao.md) | Tarefas de preenchimento e validação. |
| SDD-119 | [SDD-119-rf-evidencias.md](./SDD-119-rf-evidencias.md) | Evidências. |
| SDD-120 | [SDD-120-rf-logs-auditoria.md](./SDD-120-rf-logs-auditoria.md) | Logs de auditoria. |
| SDD-121 | [SDD-121-rf-registros-automaticos-dw-bigquery.md](./SDD-121-rf-registros-automaticos-dw-bigquery.md) | Registros automáticos via DW/BigQuery. |
| SDD-122 | [SDD-122-rf-periodos-fechamento-anual.md](./SDD-122-rf-periodos-fechamento-anual.md) | Períodos e fechamento anual. |
| SDD-123 | [SDD-123-rf-notificacoes-email.md](./SDD-123-rf-notificacoes-email.md) | Notificações por e-mail. |
| SDD-124 | [SDD-124-rf-dashboards-tarefas-performance.md](./SDD-124-rf-dashboards-tarefas-performance.md) | Dashboards de tarefas e performance. |
| SDD-125 | [SDD-125-rf-alertas-qualidade-dados-evidencias.md](./SDD-125-rf-alertas-qualidade-dados-evidencias.md) | Alertas de qualidade de dados e evidências. |
| SDD-126 | [SDD-126-rf-relatorio-inventario-exportacao.md](./SDD-126-rf-relatorio-inventario-exportacao.md) | Relatório consolidado de inventário e exportação (CSV/Excel/PDF). |

## Convenção de Numeração

| Faixa | Uso |
|-------|-----|
| SDD-000 | Introdução e diretrizes |
| SDD-001 a SDD-099 | Modelagem de dados |
| SDD-100 em diante | Requisitos funcionais |

## Como Usar

1. Comece pela [SDD-000-introducao.md](./SDD-000-introducao.md) para entender glossário e convenções.
2. Consulte o [SDD-GUIA-INTEGRACAO.md](./SDD-GUIA-INTEGRACAO.md) para dependências entre especificações.
3. Navegue pelas SDDs de modelagem para entender o banco de dados.
4. Navegue pelas SDDs de RF para entender comportamentos, telas e endpoints.
