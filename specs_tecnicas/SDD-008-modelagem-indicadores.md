# SDD-008 — Modelagem de Indicadores

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-008 |
| Título | Modelagem de Indicadores |
| Versão | 3.2 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

> **Harmonização (ver [SDD-000 §7](./SDD-000-introducao.md)):** esta SDD modela `global_indicator`, `local_indicator`, **`global_indicator_default_emission_factor`** (fator padrão do molde) e `local_indicator_emission_factor` (override por instância). A associação de **usuários** a `LocalIndicator` (preenchedor/validador) **não** é modelada aqui: usa a tabela canônica **`user_local_indicator`** definida na [SDD-012](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md). A antiga tabela `local_indicator_assignment` foi descontinuada.

## 1. Contexto e Motivação

### 1.1 Dor

O inventário precisa distinguir o **molde** do indicador (o que medir) da **instância operacional** (onde medir, por BU e tecnologia). Sem essa separação:

- Não é possível reutilizar a mesma definição em várias BUs.
- A associação a fatores de emissão fica repetida e inconsistente.
- Não há ancoragem única para registros, evidências, tarefas e responsáveis.
- O fator de emissão precisa de um **padrão herdável** pelo molde e de um **override** por instância.

### 1.2 Solução

Modelar:

- **`global_indicator`** — molde, vinculado a escopo, categoria, atividade, equipamento e combustível.
- **`local_indicator`** — instância operacional por BU + tecnologia.
- **`global_indicator_default_emission_factor`** — fator padrão do **molde** por ano (herdado por todas as instâncias).
- **`local_indicator_emission_factor`** — **override** de fator por **instância** e ano (precede o padrão no cálculo).

A associação de usuários (preenchedor/validador) é feita por `user_local_indicator` (SDD-012).

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### GlobalIndicator (molde)

- `code` é único.
- `scope_id`, `category_id`, `activity_id`, `equipment_id`, `fuel_id` e `input_unit` são obrigatórios.
- A combinação (`scope_id`, `category_id`, `activity_id`, `equipment_id`, `fuel_id`, `input_unit`) é única.
- `is_wtt` e `is_active` são flags 0/1 (default `0` e `1`).
- `is_forest` é flag 0/1 que classifica o indicador como **emissão florestal** (`1` = florestal / "flag") ou **não florestal** (`0` = "no-flag"). Default `0`. É definido na criação do Indicador Geral e herdado conceitualmente por todos os seus `LocalIndicator` (a classificação vale para o molde).
- A exclusão é bloqueada se existirem `LocalIndicator` vinculados.

#### LocalIndicator (instância local)

- Pertence a um `GlobalIndicator`, uma `BusinessUnit` e uma `Technology`.
- A combinação (`global_indicator_id`, `business_unit_id`, `technology_id`) é única.
- `name` (opcional) é o nome local exibido em telas, dashboards e views; quando ausente, deriva-se do molde + BU.
- `description` (opcional) e `notes` (opcional).
- `is_active` é flag 0/1 (default `1`).
- `created_at`/`updated_at` preenchidos pelo servidor.
- A exclusão é bloqueada se existirem `emission_record` vinculados.
- Responsáveis (preenchedores/validadores) são associados via `user_local_indicator` (SDD-012).

#### GlobalIndicatorDefaultEmissionFactor (fator padrão do molde)

- Vincula um `GlobalIndicator` (molde) a um `EmissionFactor` para um ano.
- A combinação (`global_indicator_id`, `year`) é única.
- `ar_version` default `"AR5"`.
- Herdado por todas as instâncias `LocalIndicator` do molde, salvo override.

#### LocalIndicatorEmissionFactor (override por instância)

- Vincula um `LocalIndicator` a um `EmissionFactor` para um ano.
- A combinação (`local_indicator_id`, `year`) é única.
- `ar_version` default `"AR5"`.
- Tem **precedência** sobre o fator padrão do molde no cálculo (SDD-111).
- A exclusão do `EmissionFactor` referenciado é bloqueada enquanto houver associações.

### 2.2 Geração de Instâncias

`POST /local-indicators/generate` cria instâncias `LocalIndicator` automaticamente para uma `business_unit_id`, a partir dos `GlobalIndicator` cuja atividade pertença a uma área vinculada à BU, usando a tecnologia do tipo de equipamento correspondente. Instâncias já existentes não são recriadas.

### 2.3 Integrações

- `LocalIndicator` referencia `GlobalIndicator`, `BusinessUnit` e `Technology`; é referenciado por `user_local_indicator` (SDD-012), `emission_record` (SDD-009), `evidence` (SDD-014).
- `GlobalIndicatorDefaultEmissionFactor` e `LocalIndicatorEmissionFactor` referenciam `EmissionFactor` (SDD-007) e alimentam o cálculo (SDD-111).

## 3. Modelagem de Dados

### 3.1 Tabela `global_indicator`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK | Identificador interno. |
| `code` | `String` | Sim | `UNIQUE` | Código único do indicador. |
| `name` | `String` | Sim | não nulo | Nome descritivo. |
| `scope_id` | `Integer` | Sim | FK → `scope.id`, `RESTRICT` | Escopo. |
| `category_id` | `Integer` | Sim | FK → `category.id`, `RESTRICT` | Categoria. |
| `activity_id` | `Integer` | Sim | FK → `activity.id`, `RESTRICT` | Atividade. |
| `equipment_id` | `Integer` | Sim | FK → `equipment.id`, `RESTRICT` | Equipamento. |
| `fuel_id` | `Integer` | Sim | FK → `fuel.id`, `RESTRICT` | Combustível. |
| `input_unit` | `String` | Sim | não nulo | Unidade de entrada esperada. |
| `is_wtt` | `Integer` | Não | default=0 | Flag Well-to-Tank. |
| `is_forest` | `Integer` | Não | default=0 | Classificação de emissão florestal: `1` = florestal ("flag"), `0` = não florestal ("no-flag"). |
| `is_active` | `Integer` | Não | default=1 | Flag de ativo. |
| `notes` | `String` | Não | nullable | Observações. |

**Constraints:** `UniqueConstraint("scope_id","category_id","activity_id","equipment_id","fuel_id","input_unit")`.

**Relacionamentos:** `scope`/`category`/`activity`/`equipment`/`fuel` (N:1); `local_indicators` (1:N, `RESTRICT`); `default_emission_factors` (1:N, `CASCADE`).

### 3.2 Tabela `local_indicator`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK | Identificador interno. |
| `global_indicator_id` | `Integer` | Sim | FK → `global_indicator.id`, `RESTRICT` | Indicador molde. |
| `business_unit_id` | `Integer` | Sim | FK → `business_unit.id`, `RESTRICT` | Unidade de negócio. |
| `technology_id` | `Integer` | Sim | FK → `technology.id`, `RESTRICT` | Tecnologia. |
| `name` | `String` | Não | nullable | Nome local (exibição). |
| `description` | `String` | Não | nullable | Descrição local. |
| `is_active` | `Integer` | Não | default=1 | Flag de ativo. |
| `notes` | `String` | Não | nullable | Observações. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Atualização. |

**Constraints:** `UniqueConstraint("global_indicator_id","business_unit_id","technology_id")`.

**Relacionamentos:** `global_indicator`/`business_unit`/`technology` (N:1); `local_indicator_emission_factors` (1:N, `CASCADE`); `emission_records` (1:N, `RESTRICT`); `user_local_indicators` (1:N, `CASCADE`, SDD-012).

### 3.3 Tabela `global_indicator_default_emission_factor` (fator padrão do molde)

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK | Identificador interno. |
| `global_indicator_id` | `Integer` | Sim | FK → `global_indicator.id`, `CASCADE` | Indicador molde. |
| `emission_factor_id` | `Integer` | Sim | FK → `emission_factor.id`, `RESTRICT` | Fator de emissão padrão. |
| `year` | `Integer` | Sim | não nulo | Ano de vigência. |
| `ar_version` | `String` | Sim | default="AR5" | Versão do AR. |
| `notes` | `String` | Não | nullable | Observações. |

**Constraints:** `UniqueConstraint("global_indicator_id","year")`.

**Relacionamentos:** `global_indicator` (N:1); `emission_factor` (N:1).

### 3.4 Tabela `local_indicator_emission_factor` (override por instância)

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK | Identificador interno. |
| `local_indicator_id` | `Integer` | Sim | FK → `local_indicator.id`, `CASCADE` | Instância do indicador. |
| `emission_factor_id` | `Integer` | Sim | FK → `emission_factor.id`, `RESTRICT` | Fator de emissão. |
| `year` | `Integer` | Sim | não nulo | Ano de vigência. |
| `ar_version` | `String` | Sim | default="AR5" | Versão do AR. |
| `notes` | `String` | Não | nullable | Observações. |

**Constraints:** `UniqueConstraint("local_indicator_id","year")`.

**Relacionamentos:** `local_indicator` (N:1); `emission_factor` (N:1).

### 3.5 Árvore de Indicadores (nome no front × nome no backend)

```text
FRONT (negócio)                         BACKEND (modelagem de dados)
─────────────────────────────────────────────────────────────────────────────
INDICADOR GERAL  ───────────────────►   global_indicator          ("o que medir")
  (modelo: escopo + categoria + atividade + equipamento + combustível + unidade)
  │
  ├─ Fator padrão (por ano) ─────────►   global_indicator_default_emission_factor
  │                                        └─► emission_factor
  │
  └─ 1:N
     INDICADOR LOCAL  ────────────────►   local_indicator          ("onde medir")
       (= global_indicator + business_unit + technology)
       │
       ├─ Exceção de fator (por ano) ─►   local_indicator_emission_factor
       │                                    └─► emission_factor   (prevalece sobre o padrão)
       │
       ├─ Responsáveis ───────────────►   user_local_indicator     (can_fill / can_validate)  [SDD-012]
       │
       └─ Lançamentos ────────────────►   emission_record          (consumo mensal)  [SDD-009]
```

**Resolução de fator no cálculo (SDD-111):** `local_indicator_emission_factor` (exceção da instância) tem precedência sobre `global_indicator_default_emission_factor` (padrão do molde); dentro do fator escolhido, o valor mensal precede o anual.

## 4. API / Interface

### 4.1 GlobalIndicator (molde)

| Endpoint | Descrição |
|----------|-----------|
| `GET /global-indicators` | Lista. Filtros: `scope_id`, `category_id`, `activity_id`, `equipment_id`, `fuel_id`. |
| `POST /global-indicators` | Cria. |
| `GET /global-indicators/{id}` | Detalha. |
| `PUT /global-indicators/{id}` | Atualiza. |
| `DELETE /global-indicators/{id}` | Remove (bloqueado se houver `LocalIndicator`). |
| `POST /global-indicators/batch` | Cria em lote (SDD-113). |

### 4.2 LocalIndicator (instância)

| Endpoint | Descrição |
|----------|-----------|
| `GET /local-indicators` | Lista. Filtros: `global_indicator_id`, `business_unit_id`, `technology_id`, `is_active`. |
| `POST /local-indicators` | Cria (deploy). |
| `GET /local-indicators/{id}` | Detalha. |
| `PUT /local-indicators/{id}` | Atualiza. |
| `DELETE /local-indicators/{id}` | Remove (bloqueado se houver registros). |
| `POST /local-indicators/generate` | Gera instâncias para uma `business_unit_id`. |
| `GET /local-indicators/{id}/assignments` | Responsáveis via `user_local_indicator` (SDD-012). |

### 4.3 Fatores de indicador

| Endpoint | Descrição |
|----------|-----------|
| `GET/POST /global-indicator-default-factors` | Fator padrão do molde. Filtros: `global_indicator_id`, `year`. |
| `GET/PUT/DELETE /global-indicator-default-factors/{id}` | Detalha/atualiza/remove. |
| `GET/POST /local-indicator-emission-factors` | Override por instância. Filtros: `local_indicator_id`, `year`. |
| `GET/PUT/DELETE /local-indicator-emission-factors/{id}` | Detalha/atualiza/remove. |
| `POST /local-indicator-emission-factors/batch` | Override em lote (SDD-113). |

### 4.4 Schemas

- `GlobalIndicatorBase`: `code`, `name`, `scope_id`, `category_id`, `activity_id`, `equipment_id`, `fuel_id`, `input_unit`, `is_wtt`, `is_forest`, `is_active`, `notes`.
- `LocalIndicatorBase`: `global_indicator_id`, `business_unit_id`, `technology_id`, `name`, `description`, `is_active`, `notes`.
- `LocalIndicatorResponse`: + `id`, `created_at`, `updated_at`.
- `GlobalIndicatorDefaultEmissionFactorBase`: `global_indicator_id`, `emission_factor_id`, `year`, `ar_version`, `notes`.
- `LocalIndicatorEmissionFactorBase`: `local_indicator_id`, `emission_factor_id`, `year`, `ar_version`, `notes`.

## 5. Indicações de Testes

- Unicidade do molde e da instância.
- Excluir `GlobalIndicator` com `LocalIndicator` → 409; excluir `LocalIndicator` com `emission_record` → 409.
- `global_indicator_default_emission_factor` único por (`global_indicator_id`, `year`); `local_indicator_emission_factor` único por (`local_indicator_id`, `year`).
- Excluir `EmissionFactor` referenciado por padrão/override → 409.
- Geração `POST /local-indicators/generate` cria apenas instâncias novas.
- Responsáveis consultados via `user_local_indicator` (SDD-012).
- `is_forest` aceito na criação do `global_indicator` (default `0`); filtragem por `is_forest` retorna apenas florestais/não florestais.

## 6. Critérios de Aceitação

- [ ] `global_indicator` e `local_indicator` modelados com unicidade natural.
- [ ] `global_indicator` possui `is_forest` (classificação de emissão florestal), definido na criação.
- [ ] `local_indicator` possui `name`/`description`/`updated_at`.
- [ ] `global_indicator_default_emission_factor` (molde) e `local_indicator_emission_factor` (instância) existem, únicos por ano.
- [ ] Override tem precedência sobre o padrão (validado no cálculo — SDD-111).
- [ ] Associação de usuários usa `user_local_indicator` (SDD-012), não `local_indicator_assignment`.
- [ ] Geração de instâncias por BU é idempotente.

## 7. Dependências

- [SDD-000 — Introdução e Modelo Canônico](./SDD-000-introducao.md)
- [SDD-001 — Escopos e Categorias](./SDD-001-modelagem-escopos-categorias.md)
- [SDD-002 — Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-003 — Atividades e Tecnologias](./SDD-003-modelagem-atividades-tecnologias.md)
- [SDD-004 — Equipamentos, Tipos e Combustíveis](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md)
- [SDD-007 — Fatores de Emissão](./SDD-007-modelagem-fatores-emissao.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-012 — Associações Usuário-BU e Usuário-LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)
- [SDD-009 — Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)

## 8. Decisões de Design

- **Molde / instância:** o molde define o que medir; a instância define onde medir.
- **Fator padrão do molde + override por instância:** o padrão reduz reconfiguração; o override dá flexibilidade local com precedência.
- **`name` opcional na instância:** suporta nome local em telas/views; quando ausente, deriva-se do molde + BU.
- **Responsáveis em `user_local_indicator` (SDD-012):** modelo único de associação (`can_fill`/`can_validate`), evitando duplicação com a antiga `local_indicator_assignment`.
- **Unicidade de fator por ano:** evita ambiguidade de qual fator aplicar.
- **Classificação de emissão florestal no molde (`is_forest`):** definida no Indicador Geral e herdada pelos locais, pois é característica do que se mede (não da unidade). Permite separar/relatar emissões florestais (ex.: LULUCF) das demais.

## 9. Exemplos

### 9.1 Criar indicador molde

```http
POST /global-indicators
Content-Type: application/json

{ "code": "COMB_EST_E1", "name": "Combustão estacionária - E1", "scope_id": 1, "category_id": 1,
  "activity_id": 1, "equipment_id": 1, "fuel_id": 1, "input_unit": "m3", "is_wtt": 0, "is_forest": 0, "is_active": 1 }
```

### 9.2 Fator padrão do molde

```http
POST /global-indicator-default-factors
Content-Type: application/json

{ "global_indicator_id": 10, "emission_factor_id": 12, "year": 2025, "ar_version": "AR5" }
```

### 9.3 Gerar instâncias para uma BU

```http
POST /local-indicators/generate?business_unit_id=10
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 2.0 | 2026-06-15 | Modelagem inicial de `global_indicator`, `local_indicator` e `local_indicator_emission_factor`. |
| 2.1 | 2026-06-15 | (Descontinuada) Inclusão de `local_indicator_assignment`. |
| 3.0 | 2026-06-15 | Harmonização (SDD-000 §7): adição de `global_indicator_default_emission_factor` (fator padrão do molde) e dos campos `name`/`description`/`updated_at` em `local_indicator`; remoção de `local_indicator_assignment` (associação de usuários migrada para `user_local_indicator` na SDD-012). |
| 3.1 | 2026-06-16 | Renomeação `indicator`→`global_indicator` (front "Indicador Geral") e `indicator2`→`local_indicator` (front "Indicador Local"), com derivados e endpoints; árvore front × backend incluída (§3.5). |
| 3.2 | 2026-06-16 | Inclusão da classificação `is_forest` (emissão florestal / não florestal) no `global_indicator`, definida na criação e herdada pelos locais. |
