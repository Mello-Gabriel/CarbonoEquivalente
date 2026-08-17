# SDD-000 — Introdução, Glossário e Convenções

## 1. Identificação

| Campo | Valor |
|-------|-------|
| **ID** | SDD-000 |
| **Título** | Introdução, Glossário e Convenções |
| **Versão** | 1.0 |
| **Status** | Aprovado |
| **Área** | Diretrizes Transversais |
| **Data** | 2026-06-15 |

## 2. Contexto e Motivação

### 2.1 Dor

O Sistema de Inventário de Gases de Efeito Estufa (GEE) possui um modelo de dados relativamente extenso, com múltiplas camadas de classificação (escopos, categorias, atividades, tecnologias, equipamentos, combustíveis), fatores de emissão, indicadores e registros operacionais. Sem um documento introdutório consolidado, torna-se difícil para desenvolvedores, revisores e mantenedores:

- Alinhar o significado de termos como *GlobalIndicator*, *LocalIndicator*, *FE*, *GWP*, *WTT* e *CO₂e*.
- Compreender as regras transversais que afetam todas as SDDs (ex.: sem autenticação, deleção física com `RESTRICT`, cálculo manual).
- Saber qual fonte de verdade priorizar quando há conflito entre documentação e código.

### 2.2 Solução

Esta SDD estabelece o **ponto de entrada** para toda a especificação. Ela documenta o glossário, as convenções de numeração, as fontes de verdade adotadas e as decisões transversais de design. Sempre que uma regra aqui descrita for contraditada por outra SDD, a outra SDD deve ser revisada para manter a consistência — salvo quando a contradição refletir uma mudança de comportamento aprovada, caso em que esta introdução deve ser atualizada.

## 3. Comportamento Esperado

- Todo leitor de uma SDD de modelagem ou requisito funcional deve consultar esta introdução antes.
- Termos técnicos utilizados nas demais SDDs devem ser interpretados conforme o glossário da seção 10.1.
- Decisões transversais (seção 9) aplicam-se a todas as SDDs, salvo explicitamente override.
- Links entre SDDs devem ser relativos (`./SDD-XXX-titulo.md`).

## 4. Modelagem de Dados

Não se aplica. Esta SDD é introdutória. As tabelas do sistema são descritas nas SDDs de modelagem:

- [SDD-001-modelagem-escopos-categorias.md](./SDD-001-modelagem-escopos-categorias.md)
- [SDD-002-modelagem-unidades-negocio-areas.md](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-003-modelagem-atividades-tecnologias.md](./SDD-003-modelagem-atividades-tecnologias.md)
- [SDD-004-modelagem-equipamentos-tipos-combustiveis.md](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md)
- [SDD-005-modelagem-conversoes-unidade.md](./SDD-005-modelagem-conversoes-unidade.md)
- [SDD-006-modelagem-gases-gwp.md](./SDD-006-modelagem-gases-gwp.md)
- [SDD-007-modelagem-fatores-emissao.md](./SDD-007-modelagem-fatores-emissao.md)
- [SDD-008-modelagem-indicadores.md](./SDD-008-modelagem-indicadores.md)
- [SDD-009-modelagem-registros-resultados.md](./SDD-009-modelagem-registros-resultados.md)
- [SDD-010-modelagem-views-auditoria.md](./SDD-010-modelagem-views-auditoria.md)
- [SDD-011-modelagem-usuarios-perfis-autenticacao.md](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-012-modelagem-associacoes-usuario-bu-indicator2.md](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)
- [SDD-013-modelagem-tarefas-preenchimento-validacao.md](./SDD-013-modelagem-tarefas-preenchimento-validacao.md)
- [SDD-014-modelagem-evidencias.md](./SDD-014-modelagem-evidencias.md)
- [SDD-015-modelagem-logs-auditoria.md](./SDD-015-modelagem-logs-auditoria.md)
- [SDD-016-modelagem-registros-automaticos-integracao-dw.md](./SDD-016-modelagem-registros-automaticos-integracao-dw.md)
- [SDD-017-modelagem-periodos-fechamento-anual.md](./SDD-017-modelagem-periodos-fechamento-anual.md)
- [SDD-018-modelagem-notificacoes-email.md](./SDD-018-modelagem-notificacoes-email.md)

## 5. API / Interface

Não se aplica. Os endpoints são descritos nas SDDs de requisitos funcionais (SDD-101 em diante).

## 6. Indicações de Testes

- Verificar se todas as SDDs futuras referenciam corretamente os termos deste glossário.
- Validar se links relativos entre SDDs estão funcionando.
- Garantir que decisões transversais (ex.: idioma das mensagens, sem soft delete) sejam respeitadas nos testes de API.

## 7. Critérios de Aceitação

- [ ] O glossário cobre todos os termos recorrentes nas demais SDDs.
- [ ] As convenções de numeração estão claras e são seguidas.
- [ ] As fontes de verdade estão ordenadas e justificadas.
- [ ] As decisões transversais são aplicáveis a todo o sistema.

## 8. Dependências

Nenhuma. Esta é a SDD raiz.

## 9. Decisões de Design

### 9.1 Fontes de Verdade

As próprias SDDs são a fonte de verdade do sistema. Quando houver conflito entre documentos, a prioridade é:

1. **Esta SDD-000** — modelo canônico de entidades, status e perfis, e resolução de conflitos transversais.
2. **SDDs de modelagem e de requisitos** (`specs_tecnicas/`) — comportamento, contratos e modelagem detalhados.
3. **`Descrição de funcionalidades.md`** — visão de negócio e fonte primária de requisitos.
4. **`specs_gerenciais/`** — linguagem de negócio derivada das técnicas.

### 9.2 Autenticação e Autorização

- **A autenticação é requisito do sistema** e ocorre **exclusivamente via Microsoft Entra ID** (OpenID Connect), conforme a `Descrição de funcionalidades.md` e a [SDD-011](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)/[SDD-115](./SDD-115-rf-autenticacao-login-entra-id.md). O sistema não armazena senhas; guarda `entra_id`, `email` e `name`.
- A autorização combina perfis (RBAC) e acesso por unidade de negócio (ABAC via `user_business_unit`) — ver perfis canônicos na seção 14.
- Em consequência, **todos os campos de autoria** (`*_by`, `uploaded_by`, `recipient_id`, etc.) são **FK para `user.id`** (ver seção 12, CR-10).

### 9.3 Idioma das Mensagens

- A API retorna mensagens em **português** para exclusões bloqueadas e regras de negócio (ex.: `Não é possível excluir '...': ... vinculado(s).`).
- A API retorna mensagens em **inglês** para erros genéricos do framework de API/ORM (ex.: `not found`, erros de integridade expostos pelo framework).

### 9.4 Deleção de Dados

- Predominância de `RESTRICT` no banco de dados.
- A API realiza verificação manual adicional na camada de aplicação, retornando erro 409 (Conflict) quando existem registros dependentes.
- **Não existe soft delete**; as exclusões são físicas, salvo quando a chave estrangeira impede a remoção.

### 9.5 Cálculo de Emissões

- O cálculo é **manual por ação do usuário**, via `POST /emission-records/{id}/calculate`.
- Não é executado automaticamente ao salvar um `EmissionRecord`.

### 9.6 Conversão de Unidade

- A conversão é **unidirecional** (`from_unit → to_unit`).
- Deve ser cadastrada explicitamente na tabela `unit_conversion`.
- Quando a unidade de entrada (`input_unit`) difere da unidade esperada pelo fator de emissão (`indicator_unit`), o sistema busca a conversão correspondente; se não existir, retorna erro 422.

### 9.7 Separação Indicador Geral / Indicador Local

- **Indicador Geral** (front) = `global_indicator` (backend) representa o **molde/template** do indicador ("o que medir"), definido por escopo + categoria + atividade + equipamento + combustível + unidade de entrada.
- **Indicador Local** (front) = `local_indicator` (backend) representa a **instância operacional** ("onde medir") por unidade de negócio (`business_unit`) + tecnologia.
- A geração de Indicador Local pode ser acionada pelo endpoint `POST /local-indicators/generate`.
- **Nomes de exibição × backend:** o front e os documentos de negócio usam "Indicador Geral" e "Indicador Local"; o modelo de dados usa `global_indicator` e `local_indicator` (e derivados `global_indicator_id`, `local_indicator_id`, `local_indicator_emission_factor`, `global_indicator_default_emission_factor`, `user_local_indicator`).

### 9.8 Valores Padrão

- `is_active`: padrão `1` (ativo) em `GlobalIndicator` e `LocalIndicator`.
- `is_wtt`: padrão `0` em `GlobalIndicator`.
- `ar_version`: padrão `"AR5"` em `LocalIndicatorEmissionFactor` e `EmissionRecord`.
- `status`: padrão `"draft"` em `EmissionRecord`.

### 9.9 Convenção de Numeração de SDDs

| Faixa | Uso |
|-------|-----|
| SDD-000 | Introdução e diretrizes |
| SDD-001 a SDD-099 | Modelagem de dados |
| SDD-100 em diante | Requisitos funcionais |

### 9.10 Estrutura Padrão de uma SDD

Toda SDD deve conter as seguintes seções:

1. Identificação
2. Contexto e Motivação
3. Comportamento Esperado
4. Modelagem de Dados ou API / Interface
5. API / Interface (quando relevante)
6. Indicações de Testes
7. Critérios de Aceitação
8. Dependências
9. Decisões de Design
10. Exemplos (quando relevante)
11. Histórico de Revisões

## 10. Exemplos

### 10.1 Glossário

| Termo | Significado |
|-------|-------------|
| **GEE** | Gases de Efeito Estufa |
| **GHG Protocol** | Protocolo de Gases de Efeito Estufa |
| **Scope** | Escopo de emissão (1, 2 ou 3) |
| **Category** | Categoria de emissão, filha de um escopo |
| **BU** | Business Unit / Unidade de Negócio |
| **BuType** | Tipo de unidade de negócio |
| **Area** | Área organizacional, associada a uma ou mais BUs |
| **Activity** | Atividade produtiva vinculada a uma área e categoria |
| **Technology** | Tecnologia associada a uma atividade (1:1 opcional) |
| **EquipmentType** | Tipo de equipamento vinculado a uma tecnologia |
| **Equipment** | Equipamento concreto, vinculado a um tipo |
| **Fuel** | Combustível ou insumo, vinculado a um tipo de equipamento |
| **UnitConversion** | Fator de conversão unidirecional entre unidades de um combustível |
| **Indicador Geral** (`global_indicator`) | Molde/template do indicador — "o que medir" (escopo + categoria + atividade + equipamento + combustível + unidade). Nome de exibição: "Indicador Geral". |
| **Indicador Local** (`local_indicator`) | Instância operacional por BU + tecnologia — "onde medir". Nome de exibição: "Indicador Local". |
| **LocalIndicatorEmissionFactor** | Associação entre um `LocalIndicator`, um fator de emissão, um ano e uma versão AR |
| **EmissionRecord** | Registro mensal de consumo/entrada de dados para um `LocalIndicator` |
| **EmissionResult** | Resultado do cálculo de emissão para um registro, gás e fator |
| **FE** | Fator de Emissão |
| **GWP** | Global Warming Potential / Potencial de Aquecimento Global |
| **CO₂e** | Dióxido de Carbono equivalente |
| **WTT** | Well-to-Tank (ciclo de vida do combustível) |
| **AR** | Assessment Report do IPCC (ex.: AR5, AR6) |
| **vw_alerta_gas_sem_gwp** | View que lista gases sem GWP cadastrado |
| **vw_alerta_local_indicator_sem_fe** | View que lista `LocalIndicator` sem fator de emissão associado |
| **vw_alerta_records_sem_calculo** | View que lista registros sem cálculo realizado |
| **vw_fatores_emissao_detalhados** | View de detalhamento de fatores por `LocalIndicator` |

### 10.2 Exemplo de Cálculo Simplificado

Dado um `EmissionRecord` com:

- `input_value = 10.0` GJ
- Conversão `GJ → m3` com fator `37.0`
- FE com valor `2.0` para CO₂
- GWP de CO₂ na AR5 = `1.0`

O cálculo segue:

```
corrected_value = 10.0 × 37.0 = 370.0 m3
gas_emission    = 370.0 × 2.0 = 740.0
co2eq_emission  = 740.0 × 1.0 = 740.0 CO₂e
```

Este fluxo deve ser coberto por um teste de integração ponta a ponta do cálculo de emissões.

## 11. Modelo Canônico de Entidades (quem é dono de quê)

Cada entidade é **definida em exatamente uma SDD (dona)**. Outras SDDs apenas a **referenciam**, sem redefinir colunas. Esta seção é a autoridade em caso de duplicação.

| Domínio | Entidades | SDD dona |
|---------|-----------|----------|
| Classificação GHG | `scope`, `category` | SDD-001 |
| Organização | `bu_type`, `business_unit`, `area`, `area_business_unit` | SDD-002 |
| Atividades/Tecnologia | `activity`, `technology` | SDD-003 |
| Ativos | `equipment_type`, `equipment`, `fuel` | SDD-004 |
| Conversões | `unit_conversion` | SDD-005 |
| Gases/GWP | `gas_definition`, `gwp` | SDD-006 |
| Fatores de emissão | `emission_factor_category`, `emission_factor`, `emission_factor_gas` | SDD-007 |
| Indicadores | `global_indicator`, `local_indicator`, `global_indicator_default_emission_factor`, `local_indicator_emission_factor` | SDD-008 |
| Registros/Resultados | `emission_record`, `emission_result` | SDD-009 |
| Acesso | `user`, `role`, `permission`, `role_permission`, `user_role`, `user_business_unit` | SDD-011 |
| Associação operacional | `user_local_indicator` | SDD-012 |
| Tarefas | `task` | SDD-013 |
| Evidências | `evidence` | SDD-014 |
| Auditoria | `audit_event`, `audit_trail` | SDD-015 |
| Integração DW | `automated_data_source`, `automated_record_import` | SDD-016 |
| Períodos | `reporting_period`, `annual_closure` | SDD-017 |
| Notificações | `notification_template`, `notification_queue` | SDD-018 |

## 12. Resolução de Conflitos (decisões canônicas)

> **Nota de referência:** algumas SDDs citam "SDD-000 §6", "§7" ou "§8" ao apontar para o modelo canônico/decisões. Tais referências correspondem a esta seção 12 (e às seções 11 e 13).

| ID | Decisão canônica |
|----|------------------|
| CR-1 | Associação usuário↔indicador local é **`user_local_indicator`** (`can_fill`/`can_validate`/`is_active`), dona SDD-012. A tabela `local_indicator_assignment` está **descontinuada**. |
| CR-2 | `user` é definido **somente** na SDD-011; SDD-012/013 referenciam. |
| CR-3 | `user_business_unit` é definido **somente** na SDD-011 (`role_in_bu`, `assigned_by`). |
| CR-4 | `reporting_period` é definido **somente** na SDD-017, granularidade **mensal** (`year`, `month`, `status` = open/closed/locked). |
| CR-5 | Campos canônicos do `emission_record` seguem a SDD-009 (`input_value`/`corrected_value`/`source_type`/`submitted_*`/`validated_*`/`rejected_*`); o CO₂e fica em `emission_result`. |
| CR-6 | `status` do `emission_record` inclui `calculated` (validado → calculado pelo cálculo da SDD-111). |
| CR-7 | `global_indicator_default_emission_factor` (fator padrão do molde) é modelado na SDD-008; override por instância tem precedência no cálculo. |
| CR-8 | `local_indicator` possui `name`/`description`/`updated_at` (exibição em telas/views). |
| CR-9 | `evidence` possui workflow de validação (`status`/`validated_by`/`validated_at`/`rejection_reason`) na SDD-014. |
| CR-10 | Campos de autoria (`*_by`, `uploaded_by`, `recipient_id`) são **FK para `user.id`**. |
| CR-11 | Perfis canônicos: `admin_geral`, `admin_local`, `preenchedor`, `validador`, `mantenedor`, `auditor` (com sublinhado). |
| CR-12 | Convenção de rotas: coleções no plural; instâncias locais em **`/local-indicators`** e aninhados `/local-indicators/{id}/...`. |
| CR-13 | Nomenclatura dos indicadores: **Indicador Geral** (front) = `global_indicator` (backend) e **Indicador Local** (front) = `local_indicator` (backend). Derivados: `global_indicator_id`, `local_indicator_id`, `global_indicator_default_emission_factor`, `local_indicator_emission_factor`, `user_local_indicator`. Endpoints `/global-indicators` e `/local-indicators`. Substitui os antigos `indicator`/`indicator2`. |

## 13. Status Canônicos (check constraints)

| Entidade | Valores |
|----------|---------|
| `emission_record.status` | `draft`, `filled`, `validated`, `calculated`, `rejected`, `imported` |
| `emission_record.source_type` | `manual`, `automated` |
| `task.status` | `pending`, `in_progress`, `filled`, `validated`, `rejected`, `cancelled` |
| `task.type` | `fill`, `validate` |
| `reporting_period.status` | `open`, `closed`, `locked` |
| `annual_closure.status` | `closed`, `locked` |
| `evidence.status` | `pending`, `approved`, `rejected` |
| `automated_record_import.status` | `imported`, `validated` |
| `notification_queue.status` | `pending`, `processing`, `sent`, `failed` |

## 14. Perfis de Usuário (canônicos)

| Perfil | Responsabilidades |
|--------|-------------------|
| `preenchedor` | Lança/edita registros e insere evidências nas BUs autorizadas; vê suas tarefas e o dashboard local. |
| `validador` | Aprova/reprova (com comentário) registros e evidências; não valida o que preencheu. |
| `admin_local` | Preenchimento/validação + associação de indicadores locais nas suas BUs; dashboard administrativo local. |
| `admin_geral` | Cadastros base, BUs, indicadores globais, dados acessórios; todas as BUs; dashboards globais; logs. |
| `mantenedor` | Cria/edita/exclui/aprova dados acessórios (GWP, FE, conversões, GJ) e respectivas evidências. |
| `auditor` | Somente leitura de dados, evidências e logs, nas BUs autorizadas. |

## 15. Histórico de Revisões

| Versão | Data | Autor | Descrição |
|--------|------|-------|-----------|
| 1.0 | 2026-06-15 | Equipe SDD | Criação inicial: introdução, glossário, convenções e decisões transversais. |
| 1.1 | 2026-06-16 | Harmonização | Reconciliação da autenticação (Entra ID); inclusão do modelo canônico de entidades (seção 11), da resolução de conflitos (seção 12), dos status canônicos (seção 13) e dos perfis canônicos (seção 14). |
