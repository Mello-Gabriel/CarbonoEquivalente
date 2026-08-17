# SDD-125 — RF: Alertas de Qualidade de Dados e Evidências

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-125 |
| Título | RF: Alertas de Qualidade de Dados e Evidências |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE depende da qualidade de dados de consumo, fatores de emissão, evidências documentais e registros importados de Data Warehouse (DW). Hoje, inconsistências só são percebidas tardiamente, no momento do fechamento ou da auditoria:

- Registros de consumo podem ser lançados com valores nulos, zerados ou fora da faixa histórica esperada.
- Indicadores ativos podem ficar sem fator de emissão associado, impedindo o cálculo.
- Evidências documentais (faturas, notas fiscais, relatórios) podem não ser anexadas, fragilizando a auditoria.
- Importações automáticas do DW podem chegar com erros de mapeamento, unidades incompatíveis ou dados brutos inconsistentes.

Sem um módulo de alertas centralizado, cada problema exige consultas manuais e o risco de publicar resultados incorretos é alto.

### 1.2 Solução

Criar um módulo de **Alertas de Qualidade de Dados e Evidências** que verifica, periodicamente ou sob demanda, regras de qualidade predefinidas e apresenta os problemas em uma única tela de monitoramento. Os alertas são derivados de views de auditoria e de comparações estatísticas simples, sem alterar os registros originais.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### Tipos de Alerta

| Tipo | Descrição | Severidade padrão |
|------|-----------|-------------------|
| `missing_value` | `EmissionRecord` com `input_value` nulo, zerado ou negativo. | Alta |
| `outlier` | `EmissionRecord` cujo valor mensal desvia mais do que o limiar configurado em relação à média histórica do mesmo `LocalIndicator`. | Média |
| `missing_evidence` | `EmissionRecord` ou `LocalIndicator` sem evidência (`evidence`) vinculada para o período correspondente. | Média |
| `missing_factor` | `LocalIndicator` ativo sem associação de fator de emissão (`local_indicator_emission_factor`). | Alta |
| `dw_quality` | `AutomatedRecordImport` com `validation_errors` preenchido ou `mapped_data` incompleto. | Alta |
| `dw_source_changed` | Estrutura da tabela/consulta de origem do DW mudou (colunas esperadas ausentes ou novas), em relação ao mapeamento configurado na `AutomatedDataSource`. | Alta |
| `dw_missing_expected` | Dados esperados não chegaram da origem: fonte ativa sem importação para o período esperado, ou volume abaixo do histórico. | Alta |
| `dw_new_data` | Novos dados detectados na origem (novos `external_id` não vistos antes), aguardando importação/validação. | Média |
| `dw_missing_global_indicator` | Linha importada do DW não casa com nenhum `LocalIndicator` (BU/tecnologia/combustível) — novo dado sem indicador correspondente. | Alta |
| `dw_manual_gap` | `LocalIndicator` ativo esperado para o período que **não** é coberto por nenhuma fonte automática — precisa de lançamento manual. | Média |

#### Severidade

- `high` (vermelho): impede ou compromete o cálculo/auditoria (valores ausentes, fatores ausentes, erros DW).
- `medium` (âmbar): sinaliza risco de qualidade ou conformidade (outlier, evidência ausente).
- `low` (azul): informações ou pendências menores.

#### Ciclo de Vida

- Os alertas são **reativos e derivados**: não são entidades persistentes editáveis, mas resultados de views/consultas.
- A atualização ocorre por meio de `POST /alerts/refresh` (sob demanda) ou por agendamento diário.
- Quando a causa raiz é corrigida (ex.: valor preenchido, evidência anexada, fator associado), o alerta desaparece na próxima atualização.
- Não há exclusão manual de alerta individual.

#### Outliers

- A referência histórica considera os últimos 12 meses concluídos do mesmo `LocalIndicator`.
- Registros com menos de 3 meses de histórico não geram alerta de outlier.
- O limiar padrão é 100% de desvio em relação à média histórica (configurável por `LocalIndicator` ou globalmente).
- O cálculo ignora valores nulos, zerados ou negativos.

#### Evidências

- Para `EmissionRecord`: verifica a existência de `evidence` vinculada ao registro com mesmo `year` e `month`.
- Para `LocalIndicator`: verifica a existência de `evidence` vinculada ao indicador com mesmo `year` (granularidade anual) ou `year`/`month` (granularidade mensal).

### 2.2 Fluxos Principais

#### Consulta de alertas

1. O usuário acessa a tela **Alertas e Auditoria**.
2. O sistema chama os endpoints de cada categoria de alerta.
3. Os alertas são exibidos agrupados por tipo e severidade, com contadores e detalhamento.

#### Atualização sob demanda

1. O usuário clica em **Atualizar alertas**.
2. O sistema executa `POST /alerts/refresh`.
3. Cada view/consulta é reexecutada e os resultados são retornados.

#### Navegação para correção

1. O usuário seleciona um alerta.
2. O sistema apresenta link para a tela de edição correspondente (`EmissionRecord`, `LocalIndicator`, `AutomatedRecordImport`, etc.).
3. Após a correção, o alerta deixa de aparecer na próxima atualização.

### 2.3 Fluxos de Erro

- View de alerta inexistente ou query inválida → 500 com log no servidor.
- Limiar de outlier inválido (negativo ou maior que 10000%) → 422.
- Período de referência inválido nos filtros → 422.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /alerts/missing-values` | Retorna `EmissionRecord` com valores ausentes, zerados ou negativos. Filtros: `local_indicator_id`, `year`, `month`. |
| `GET /alerts/outliers` | Retorna `EmissionRecord` com valores fora da faixa histórica. Filtros: `local_indicator_id`, `year`, `month`, `threshold` (decimal, ex.: `1.0` para 100%). |
| `GET /alerts/missing-evidences` | Retorna `EmissionRecord` e `LocalIndicator` sem evidência para o período. Filtros: `entity_type` (`emission_record` ou `local_indicator`), `year`, `month`. |
| `GET /alerts/missing-factors` | Retorna `LocalIndicator` ativos sem fator associado. Filtro: `business_unit_id`. |
| `GET /alerts/dw-quality` | Retorna `AutomatedRecordImport` com problemas de qualidade. Filtros: `automated_data_source_id`, `status`. |
| `GET /alerts/dw-source-changed` | Fontes cuja estrutura de origem divergiu do mapeamento configurado (colunas ausentes/novas). |
| `GET /alerts/dw-missing-expected` | Fontes ativas sem importação esperada no período ou com volume abaixo do histórico. Filtros: `automated_data_source_id`, `year`, `month`. |
| `GET /alerts/dw-new-data` | Novos `external_id` detectados na origem, ainda não importados/validados. |
| `GET /alerts/dw-missing-global_indicator` | Linhas importadas sem `LocalIndicator` correspondente. |
| `GET /alerts/dw-manual-gap` | `LocalIndicator` ativos do período não cobertos por nenhuma fonte automática (necessitam lançamento manual). Filtros: `business_unit_id`, `year`, `month`. |
| `GET /alerts/summary` | Retorna contadores de alertas por tipo e severidade. |
| `POST /alerts/refresh` | Reexecuta todas as consultas de alerta e retorna o `summary` atualizado. |

### 3.2 Tela

**Título:** Alertas e Auditoria  
**Caminho sugerido:** `/alerts`

A tela deve conter:

- Cabeçalho com título, descrição e botão **Atualizar alertas**.
- Cards de resumo por tipo, com cor de severidade e contador.
- Seções expansíveis para cada categoria de alerta:
  - Valores ausentes ou inválidos.
  - Outliers.
  - Evidências ausentes.
  - Fatores de emissão ausentes.
  - Qualidade de dados DW.
- Tabela com as colunas principais de cada alerta e link para a entidade correspondente.
- Mensagem vazia amigável quando não houver alertas.

### 3.3 Schemas

#### AlertSummary

```json
{
  "total": 15,
  "by_type": {
    "missing_value": 3,
    "outlier": 2,
    "missing_evidence": 5,
    "missing_factor": 4,
    "dw_quality": 1
  },
  "by_severity": {
    "high": 8,
    "medium": 7,
    "low": 0
  }
}
```

#### AlertItem (resposta genérica)

```json
{
  "type": "missing_value",
  "severity": "high",
  "entity_type": "emission_record",
  "entity_id": 123,
  "local_indicator_id": 45,
  "year": 2026,
  "month": 5,
  "message": "Valor de entrada nulo ou inválido para o registro.",
  "details": {
    "input_value": 0,
    "input_unit": "litros"
  }
}
```

## 4. Indicações de Testes

### 4.1 Ausência de Valores

- `EmissionRecord` com `input_value = 0` → alerta `missing_value`.
- `EmissionRecord` com `input_value < 0` → alerta `missing_value`.
- `EmissionRecord` com `input_value > 0` → sem alerta.

### 4.2 Outliers

- Registro com valor 5× acima da média dos últimos 12 meses e limiar de 100% → alerta.
- Registro com valor 1,2× acima da média e limiar de 100% → sem alerta.
- `LocalIndicator` com menos de 3 meses históricos → sem alerta, independentemente do valor.

### 4.3 Evidências

- `EmissionRecord` sem `evidence` para o mesmo ano/mês → alerta.
- `EmissionRecord` com `evidence` anual (e não mensal) para o mesmo ano → alerta quando a regra exige granularidade mensal.
- `LocalIndicator` com `evidence` anual para o ano → sem alerta na regra anual.

### 4.4 Fatores

- `LocalIndicator` ativo sem `local_indicator_emission_factor` → alerta.
- `LocalIndicator` inativo (`is_active = 0`) sem fator → sem alerta.
- `LocalIndicator` ativo com fator associado → sem alerta.

### 4.5 DW

- `AutomatedRecordImport` com `validation_errors` preenchido → alerta `dw_quality`.
- `AutomatedRecordImport` com `mapped_data` faltando `input_unit` → alerta.
- `AutomatedRecordImport` validado sem erros → sem alerta.

### 4.6 Resumo e Refresh

- `GET /alerts/summary` retorna contadores consistentes com as listagens.
- `POST /alerts/refresh` reflete alterações feitas nos registros de origem.

## 5. Critérios de Aceitação

- [ ] A tela de alertas exibe as cinco categorias de qualidade de dados e evidências.
- [ ] Alertas de valores ausentes/inválidos são gerados para `EmissionRecord` com `input_value` nulo, zero ou negativo.
- [ ] Alertas de outlier comparam o valor mensal com a média histórica dos últimos 12 meses e respeitam o limiar configurado.
- [ ] Alertas de evidência ausente verificam `evidence` vinculada ao `EmissionRecord` ou `LocalIndicator` para o período correspondente.
- [ ] Alertas de fator ausente identificam `LocalIndicator` ativos sem `local_indicator_emission_factor`.
- [ ] Alertas de qualidade DW identificam `AutomatedRecordImport` com erros de validação ou mapeamento incompleto.
- [ ] O endpoint `POST /alerts/refresh` atualiza todos os alertas sob demanda.
- [ ] Cada alerta permite navegação direta para a tela de correção da entidade de origem.
- [ ] Alertas desaparecem automaticamente quando a causa raiz é corrigida.

## 6. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md)
- [SDD-009 — Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)
- [SDD-014 — Modelagem de Evidências](./SDD-014-modelagem-evidencias.md)
- [SDD-016 — Modelagem de Registros Automáticos e Integração DW](./SDD-016-modelagem-registros-automaticos-integracao-dw.md)
- [SDD-107 — RF: Cadastro de Fatores de Emissão](./SDD-107-rf-cadastro-fatores-emissao.md)
- [SDD-110 — RF: Lançamento de Consumo](./SDD-110-rf-lancamento-consumo.md)
- [SDD-112 — RF: Alertas e Auditoria](./SDD-112-rf-alertas-auditoria.md)

## 7. Decisões de Design

- **Alertas derivados de views/consultas:** optou-se por não criar uma tabela de alertas persistente, reduzindo complexidade e garantindo que os dados exibidos estejam sempre atualizados com o estado atual do inventário.
- **Cálculo de outlier por média móvel:** usa os últimos 12 meses do mesmo `LocalIndicator` para manter a regra simples e independente de configuração por usuário. Limiar configurável permite ajuste futuro.
- **Separação por entidade na evidência:** `EmissionRecord` exige evidência mensal; `LocalIndicator` pode aceitar evidência anual ou mensal, conforme sua granularidade operacional.
- **Integração com DW:** os alertas de qualidade DW consomem diretamente `automated_record_import.validation_errors` e `mapped_data`, sem duplicar regras de validação.
- **Extensibilidade:** novos tipos de alerta podem ser adicionados como novas views/endpoints sem alterar o esquema de dados transacional.

## 8. Exemplos

### 8.1 Resumo de alertas

```http
GET /alerts/summary
```

Resposta:

```json
{
  "total": 15,
  "by_type": {
    "missing_value": 3,
    "outlier": 2,
    "missing_evidence": 5,
    "missing_factor": 4,
    "dw_quality": 1
  },
  "by_severity": {
    "high": 8,
    "medium": 7,
    "low": 0
  }
}
```

### 8.2 Alerta de valor ausente

```http
GET /alerts/missing-values
```

Resposta:

```json
[
  {
    "type": "missing_value",
    "severity": "high",
    "entity_type": "emission_record",
    "entity_id": 123,
    "local_indicator_id": 45,
    "year": 2026,
    "month": 5,
    "message": "Valor de entrada zerado para o registro de emissão.",
    "details": {
      "input_value": 0,
      "input_unit": "litros"
    }
  }
]
```

### 8.3 Alerta de outlier

```http
GET /alerts/outliers?threshold=1.0
```

Resposta:

```json
[
  {
    "type": "outlier",
    "severity": "medium",
    "entity_type": "emission_record",
    "entity_id": 124,
    "local_indicator_id": 45,
    "year": 2026,
    "month": 5,
    "message": "Valor 5,2× acima da média histórica dos últimos 12 meses.",
    "details": {
      "input_value": 15000,
      "historical_average": 2885,
      "deviation_ratio": 4.2
    }
  }
]
```

### 8.4 Alerta de qualidade DW

```http
GET /alerts/dw-quality
```

Resposta:

```json
[
  {
    "type": "dw_quality",
    "severity": "high",
    "entity_type": "automated_record_import",
    "entity_id": 77,
    "automated_data_source_id": 3,
    "year": 2026,
    "month": 5,
    "message": "Importação do DW possui erros de validação.",
    "details": {
      "external_id": "BU-01-2026-05",
      "validation_errors": [
        "input_unit 'litros' não possui conversão para a unidade esperada do indicador"
      ]
    }
  }
]
```

### 8.5 Atualização dos alertas

```http
POST /alerts/refresh
```

Resposta:

```json
{
  "refreshed_at": "2026-06-15T10:00:00",
  "summary": {
    "total": 15,
    "by_type": { "missing_value": 3, "outlier": 2, "missing_evidence": 5, "missing_factor": 4, "dw_quality": 1 },
    "by_severity": { "high": 8, "medium": 7, "low": 0 }
  }
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do módulo de alertas de qualidade de dados e evidências. |
