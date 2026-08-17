# Diagrama Entidade-Relacionamento — Sistema de Inventário GEE

> **Nota de autoridade:** este diagrama ilustra o núcleo de classificação e cálculo. A **fonte canônica** do modelo de dados (incluindo nomes de colunas, entidades de governança — usuários, tarefas, evidências, auditoria, períodos, notificações — e a resolução de conflitos) é a **[SDD-000](./SDD-000-introducao.md) (seções 11–13)** e as SDDs de modelagem (SDD-001 a SDD-018). Em caso de divergência entre este diagrama e as SDDs, **prevalecem as SDDs**. Notavelmente: `user_local_indicator` substitui `local_indicator_assignment`; `local_indicator` possui `name`/`description`; existe `global_indicator_default_emission_factor`; `reporting_period` é mensal (`year`/`month`/`status`).

```mermaid
erDiagram
    %% Classificação GHG Protocol
    SCOPE ||--o{ CATEGORY : possui
    CATEGORY ||--o{ ACTIVITY : enquadra
    CATEGORY ||--o{ EMISSION_FACTOR : classifica
    CATEGORY ||--o{ GLOBAL_INDICATOR : classifica

    %% Estrutura organizacional
    BU_TYPE ||--o{ BUSINESS_UNIT : tipifica
    BUSINESS_UNIT ||--o{ BUSINESS_UNIT : "pai/filho"
    BUSINESS_UNIT ||--o{ LOCAL_INDICATOR : possui
    AREA ||--o{ ACTIVITY : abriga
    AREA ||--o{ AREA_BUSINESS_UNIT : associa
    BUSINESS_UNIT ||--o{ AREA_BUSINESS_UNIT : associa

    %% Tecnologia e equipamentos
    ACTIVITY ||--o| TECHNOLOGY : "1:1 opcional"
    TECHNOLOGY ||--o{ EQUIPMENT_TYPE : agrupa
    EQUIPMENT_TYPE ||--o{ EQUIPMENT : possui
    EQUIPMENT_TYPE ||--o{ FUEL : possui
    EQUIPMENT ||--o{ GLOBAL_INDICATOR : mede
    FUEL ||--o{ GLOBAL_INDICATOR : consome

    %% Conversões de unidade
    FUEL ||--o{ UNIT_CONVERSION : possui

    %% Gases e GWP
    GAS_DEFINITION ||--o{ GWP : possui
    GAS_DEFINITION ||--o{ EMISSION_FACTOR_GAS : compoe
    GAS_DEFINITION ||--o{ EMISSION_RESULT : resulta

    %% Fatores de emissão
    EMISSION_FACTOR_CATEGORY ||--o{ EMISSION_FACTOR : categoriza
    EMISSION_FACTOR ||--o{ EMISSION_FACTOR_GAS : contem
    EMISSION_FACTOR ||--o{ GLOBAL_INDICATOR_DEFAULT_EMISSION_FACTOR : "fator padrão"
    EMISSION_FACTOR ||--o{ LOCAL_INDICATOR_EMISSION_FACTOR : "override instância"
    EMISSION_FACTOR ||--o{ EMISSION_RESULT : aplicado

    %% Indicadores
    SCOPE ||--o{ GLOBAL_INDICATOR : classifica
    ACTIVITY ||--o{ GLOBAL_INDICATOR : contextualiza
    GLOBAL_INDICATOR ||--o{ LOCAL_INDICATOR : instancia
    GLOBAL_INDICATOR ||--o{ GLOBAL_INDICATOR_DEFAULT_EMISSION_FACTOR : "fator padrão"

    LOCAL_INDICATOR ||--o{ LOCAL_INDICATOR_EMISSION_FACTOR : "override fator"
    LOCAL_INDICATOR ||--o{ EMISSION_RECORD : coleta
    TECHNOLOGY ||--o{ LOCAL_INDICATOR : "override opcional"

    %% Registros e resultados
    EMISSION_RECORD ||--o{ EMISSION_RESULT : gera
    UNIT_CONVERSION ||--o{ EMISSION_RECORD : "conversão aplicada"

    %% Entidades
    SCOPE {
        int id PK
        string code UK
        string name
    }

    CATEGORY {
        int id PK
        int scope_id FK
        string code UK
        string name
        string description
    }

    ACTIVITY {
        int id PK
        int area_id FK
        int category_id FK
        string code
        string name
        string description
    }

    AREA {
        int id PK
        string code UK
        string name
        string description
    }

    AREA_BUSINESS_UNIT {
        int area_id PK, FK
        int business_unit_id PK, FK
    }

    BU_TYPE {
        int id PK
        string code UK
        string name
    }

    BUSINESS_UNIT {
        int id PK
        int type_id FK
        int parent_id FK
        string code UK
        string name
        string country
    }

    TECHNOLOGY {
        int id PK
        int activity_id FK
        string name UK
        string description
    }

    EQUIPMENT_TYPE {
        int id PK
        int technology_id FK
        string name UK
        string description
    }

    EQUIPMENT {
        int id PK
        int equipment_type_id FK
        string code
        string name
        string description
    }

    FUEL {
        int id PK
        int equipment_type_id FK
        string name
        string default_unit
        string description
    }

    UNIT_CONVERSION {
        int id PK
        int fuel_id FK
        string from_unit
        string to_unit
        float factor
    }

    GAS_DEFINITION {
        int id PK
        string code UK
        string name
        string display_name
        string column_name
    }

    GWP {
        int id PK
        int gas_id FK
        string ar_version
        float value
    }

    EMISSION_FACTOR_CATEGORY {
        int id PK
        string code UK
        string name
        string description
    }

    EMISSION_FACTOR {
        int id PK
        int category_id FK
        int scope_id FK
        int technology_id FK
        int fuel_id FK
        int equipment_type_id FK
        int emission_factor_category_id FK
        string name
        string indicator_unit
        int year
        int month
        string ar_version
    }

    EMISSION_FACTOR_GAS {
        int id PK
        int emission_factor_id FK
        int gas_id FK
        float fe_value
    }

    GLOBAL_INDICATOR {
        int id PK
        string code UK
        string name
        int scope_id FK
        int category_id FK
        int activity_id FK
        int equipment_id FK
        int fuel_id FK
        string input_unit
        int is_wtt
        int is_forest
        int is_active
        string notes
    }

    GLOBAL_INDICATOR_DEFAULT_EMISSION_FACTOR {
        int id PK
        int global_indicator_id FK
        int emission_factor_id FK
        int year
        string ar_version
        string notes
    }

    LOCAL_INDICATOR {
        int id PK
        int global_indicator_id FK
        int business_unit_id FK
        int technology_id FK
        int is_active
        string notes
        datetime created_at
    }

    LOCAL_INDICATOR_EMISSION_FACTOR {
        int id PK
        int local_indicator_id FK
        int emission_factor_id FK
        int year
        string ar_version
        string notes
    }

    EMISSION_RECORD {
        int id PK
        int local_indicator_id FK
        int unit_conversion_id FK
        int year
        int month
        float input_value
        string input_unit
        float corrected_value
        string corrected_unit
        string ar_version
        string status
        datetime created_at
        datetime updated_at
    }

    EMISSION_RESULT {
        int id PK
        int emission_record_id FK
        int emission_factor_id FK
        int gas_id FK
        string ar_version
        float fe_value
        float gas_emission
        float gwp_value
        float co2eq_emission
        datetime calculated_at
    }
```

## Legenda de Cardinalidade

- `||--o{` : um para muitos
- `||--o|` : um para um opcional
- PK : Primary Key
- FK : Foreign Key
- UK : Unique Key

## Observações

- `technology_id` em `LOCAL_INDICATOR` é opcional. Quando nulo, a tecnologia efetiva é derivada da cadeia `GLOBAL_INDICATOR → EQUIPMENT → EQUIPMENT_TYPE → TECHNOLOGY`.
- `GLOBAL_INDICATOR_DEFAULT_EMISSION_FACTOR` representa o fator padrão do molde, herdado por todas as instâncias `LOCAL_INDICATOR`.
- `LOCAL_INDICATOR_EMISSION_FACTOR` representa o override por instância, tendo precedência sobre o fator padrão no cálculo.
