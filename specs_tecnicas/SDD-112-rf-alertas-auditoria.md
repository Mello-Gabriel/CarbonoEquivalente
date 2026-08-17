# SDD-112 — RF: Alertas e Auditoria de Consistência

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-112 |
| Título | RF: Alertas e Auditoria de Consistência |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Inconsistências de configuração do inventário (gases sem GWP, indicadores sem fator, registros sem cálculo, vínculos órfãos) só são percebidas tardiamente, no fechamento ou na auditoria, impedindo o cálculo ou produzindo resultados incompletos.

### 1.2 Solução

Disponibilizar um conjunto de **alertas de consistência** derivados de views de auditoria, que apontam problemas estruturais do inventário em tempo real, além do detalhamento dos fatores efetivos de cada indicador local. Estes alertas são complementares aos **alertas de qualidade de dados** (SDD-125): esta SDD trata de consistência de configuração/cálculo; a SDD-125 trata de qualidade dos valores e evidências.

## 2. Comportamento Esperado

### 2.1 Tipos de Alerta

| Alerta | Origem (view) | Descrição | Severidade |
|--------|---------------|-----------|------------|
| Gases sem GWP | `vw_alerta_gas_sem_gwp` | Gases usados em fatores de emissão que não possuem valor de GWP cadastrado. | Alta |
| Indicador sem fator | `vw_alerta_local_indicator_sem_fe` | `LocalIndicator` ativos sem associação de fator de emissão. | Alta |
| Indicador sem fator compatível | `vw_alerta_local_indicator_sem_match` | `LocalIndicator` ativos sem nenhum `EmissionFactor` cujos atributos (escopo, categoria, tecnologia, combustível, unidade) coincidam. | Média |
| Registros sem cálculo | `vw_alerta_records_sem_calculo` | Registros de emissão pendentes de cálculo (status anterior a `calculated`). | Média |
| Vínculos órfãos | consulta direta | Contagem de entidades com vínculos opcionais ausentes (ex.: unidades de negócio sem tipo). | Baixa |

### 2.2 Regras de Negócio

- Os alertas são **reativos e derivados**: não são entidades persistentes; refletem o estado atual das tabelas.
- Quando a causa raiz é corrigida (GWP cadastrado, fator associado, registro calculado), o alerta deixa de aparecer na próxima consulta.
- O **detalhamento de fatores** (`vw_fatores_emissao_detalhados`) lista, por `LocalIndicator`, ano e versão de AR, cada gás com seu `fe_value`, `gwp_value` e a taxa de CO₂e (`fe_value × gwp_value`).
- O acesso aos alertas respeita o escopo de visualização do usuário (auditores e administradores; usuários locais veem alertas de suas BUs).
- A consulta a alertas é uma ação de leitura e não altera registros.

### 2.3 Fluxos Principais

#### Consulta de alertas
1. O usuário acessa a tela de Alertas e Auditoria.
2. O sistema consulta cada categoria e exibe contadores e detalhamento.

#### Navegação para correção
1. O usuário seleciona um alerta.
2. O sistema apresenta link para a tela de correção (cadastro de GWP, associação de fator, cálculo do registro, etc.).
3. Após a correção, o alerta desaparece na próxima atualização.

#### Detalhamento de fatores de um indicador local
1. O usuário abre o `LocalIndicator` e a aba de Fatores efetivos.
2. O sistema consulta `vw_fatores_emissao_detalhados` para o `LocalIndicator`.

### 2.4 Fluxos de Erro

- View inexistente/consulta inválida → 500 com log no servidor.
- `LocalIndicator` inexistente no detalhamento → retorna lista vazia.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /alerts/missing-gwp` | Gases em fatores sem GWP (`vw_alerta_gas_sem_gwp`). |
| `GET /alerts/missing-fe` | `LocalIndicator` ativos sem fator (`vw_alerta_local_indicator_sem_fe`). |
| `GET /alerts/missing-factor-match` | `LocalIndicator` ativos sem fator compatível por atributos (`vw_alerta_local_indicator_sem_match`). |
| `GET /alerts/pending-calculation` | Registros pendentes de cálculo (`vw_alerta_records_sem_calculo`). |
| `GET /alerts/orphaned` | Contagem de vínculos órfãos (ex.: BUs sem tipo). |
| `GET /local-indicators/{id}/factors` | Detalhamento de fatores efetivos do `LocalIndicator` (`vw_fatores_emissao_detalhados`). |

### 3.2 Tela

**Título:** Alertas e Auditoria

- Cabeçalho com botão de atualizar.
- Cards de resumo por tipo, com cor de severidade e contador.
- Seções expansíveis por categoria, com tabela e link para a entidade de origem.
- Mensagem amigável quando não houver alertas.

### 3.3 Schemas (representativos)

- `MissingGwpItem`: `id`, `emission_factor_id`, `gas_id`, `display_name`.
- `MissingFeItem`: `id` (`local_indicator_id`), `global_indicator_id`, `global_indicator_code`, `bu_name`.
- `PendingCalcItem`: `id` (`emission_record_id`), `local_indicator_id`, `global_indicator_code`, `created_at`.
- `OrphanedSummary`: `{ "business_units_no_type": int }`.
- `FactorDetailItem`: `local_indicator_id`, `year`, `ar_version`, `gas_name`, `fe_value`, `gwp_value`, `co2eq_rate`.

## 4. Indicações de Testes

- Gás usado em fator sem GWP aparece em `missing-gwp`; após cadastrar GWP, desaparece.
- `LocalIndicator` ativo sem fator aparece em `missing-fe`; inativo não aparece.
- `LocalIndicator` sem `EmissionFactor` compatível por atributos aparece em `missing-factor-match`.
- Registro pendente de cálculo aparece em `pending-calculation`; após calcular, desaparece.
- `orphaned` retorna contagem de BUs sem tipo.
- Detalhamento de fatores retorna `fe_value`, `gwp_value` e `co2eq_rate` por gás.

## 5. Critérios de Aceitação

- [ ] A tela exibe os alertas de consistência (GWP ausente, indicador sem fator, sem fator compatível, registros sem cálculo, órfãos).
- [ ] Os alertas são derivados de views e desaparecem quando a causa é corrigida.
- [ ] O detalhamento de fatores de um `LocalIndicator` retorna gás, `fe_value`, `gwp_value` e taxa de CO₂e.
- [ ] O acesso respeita o escopo de visualização do usuário.

## 6. Dependências

- [SDD-010 — Modelagem de Views de Auditoria](./SDD-010-modelagem-views-auditoria.md)
- [SDD-008 — Modelagem de Indicadores](./SDD-008-modelagem-indicadores.md)
- [SDD-009 — Modelagem de Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)
- [SDD-109 — RF: Associação de Fatores a Indicadores](./SDD-109-rf-associacao-fatores-indicadores.md)
- [SDD-111 — RF: Cálculo de Emissões](./SDD-111-rf-calculo-emissoes.md)
- [SDD-125 — RF: Alertas de Qualidade de Dados e Evidências](./SDD-125-rf-alertas-qualidade-dados-evidencias.md)

## 7. Decisões de Design

- **Alertas derivados de views:** sem tabela persistente de alertas; o estado exibido é sempre atual.
- **Separação consistência × qualidade:** esta SDD cobre problemas estruturais de configuração/cálculo; a SDD-125 cobre qualidade dos valores e evidências, evitando sobreposição.
- **Detalhamento de fatores como apoio à auditoria:** permite conferir, por indicador local, a taxa efetiva de CO₂e que será aplicada.

## 8. Exemplos

### 8.1 Indicadores ativos sem fator

```http
GET /alerts/missing-fe
```

Resposta:
```json
[
  { "id": 42, "global_indicator_id": 10, "global_indicator_code": "COMB_EST_E1", "bu_name": "Fábrica Norte" }
]
```

### 8.2 Detalhamento de fatores de um indicador local

```http
GET /local-indicators/42/factors
```

Resposta:
```json
[
  { "local_indicator_id": 42, "year": 2025, "ar_version": "AR5", "gas_name": "CO₂", "fe_value": 2.016, "gwp_value": 1.0, "co2eq_rate": 2.016 }
]
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial dos alertas de consistência e do detalhamento de fatores, derivados das views de auditoria. |
