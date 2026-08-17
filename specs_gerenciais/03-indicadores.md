# Indicadores

## Em resumo

O sistema separa **o que medir** — o **Indicador Geral** (um modelo padrão) — de **onde medir** — o **Indicador Local** (aplicado a uma unidade específica). É no Indicador Local que os consumos são preenchidos e a ele que se associam os responsáveis e os fatores de emissão.

## Por que importa

Essa separação permite definir uma medição uma única vez e reaproveitá-la em várias unidades, com consistência. Também deixa explícito quem cuida de cada medição em cada unidade — base para distribuir tarefas e responsabilizar.

## Como os indicadores se organizam

```
INDICADOR GERAL  ("o que medir" — modelo padrão da empresa)
  exemplo: "Consumo de diesel em caldeiras"
  │
  ├─ Classificação: emissão FLORESTAL ou NÃO FLORESTAL   (definida na criação)
  │
  ├─ Fator de emissão padrão (por ano)
  │     usado por todas as unidades, salvo exceção
  │
  └─ aplica-se a cada unidade, virando…
        │
        INDICADOR LOCAL  ("onde medir" = Indicador Geral + unidade + tecnologia)
          exemplo: "Consumo de diesel em caldeiras — Fábrica Norte"
          │
          ├─ Exceção de fator (por ano)   → quando a unidade precisa de um fator próprio
          │                                  (prevalece sobre o padrão)
          ├─ Responsáveis                  → preenchedores e validadores
          └─ Lançamentos mensais           → consumos preenchidos, que geram as emissões (CO₂e)
```

Em resumo: um **Indicador Geral** vira vários **Indicadores Locais** (um por unidade/tecnologia). O preenchimento de dados, os responsáveis e as emissões acontecem sempre no **Indicador Local**.

## O que o sistema faz

- **Indicador Geral (modelo):** define um padrão de medição (combinação de escopo, categoria, atividade, equipamento, combustível e unidade). Na criação, é **classificado como emissão florestal ou não florestal** — classificação que vale para todos os seus Indicadores Locais e permite relatar separadamente as emissões florestais.
- **Indicador Local:** aplica um Indicador Geral a uma unidade de negócio + tecnologia. Pode receber um nome local para facilitar a leitura.
- **Implantação (deploy):** cria os Indicadores Locais de uma unidade — manualmente ou de forma assistida, gerando de uma vez os indicadores aplicáveis àquela unidade.
- **Fatores de emissão do indicador:**
  - **Fator padrão (do modelo):** definido uma vez por ano e herdado por todas as unidades.
  - **Exceção por unidade (override):** quando uma unidade precisa de um fator diferente, ele prevalece sobre o padrão.
- **Responsáveis:** associa preenchedores e validadores a cada Indicador Local (uma pessoa pode ter os dois papéis em indicadores diferentes; vários responsáveis por indicador são permitidos).

## Regras importantes

- Cada combinação de Indicador Geral + unidade + tecnologia é única (não há Indicador Local duplicado).
- Um responsável só pode ser associado a indicadores de unidades às quais tem acesso, e precisa estar ativo.
- Definir o fator (padrão ou exceção) é pré-requisito para o cálculo das emissões daquele indicador.
- Associar responsáveis é o que dispara a geração das **tarefas** mensais de preenchimento e validação.

## Quem é responsável

- **Administrador geral:** cria os Indicadores Gerais (modelos) e os fatores padrão.
- **Administrador local:** implanta Indicadores Locais na sua unidade e associa os responsáveis.
- **Mantenedor de dados de referência:** define fatores de emissão e exceções por unidade.

---

**Rastreabilidade (uso interno):** corresponde às especificações técnicas SDD-108 (gestão de indicadores locais), SDD-109 (fator padrão e exceção por unidade) e SDD-117 (associação de responsáveis). Conceitos relacionados em SDD-008. Edições aqui devem ser refletidas nessas SDDs.
