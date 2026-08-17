# SDD-005 — Modelagem de Conversões de Unidade

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-005 |
| Título | Modelagem de Conversões de Unidade |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O consumo de combustível é informado em unidades variadas (litros, m³, kg, t, GJ), mas o fator de emissão exige uma unidade específica. Sem uma tabela de conversões:

- O lançamento de consumo não poderia ser normalizado para a unidade do fator de emissão.
- Cada cálculo dependeria de fatores de conversão implícitos e não auditáveis.

### 1.2 Solução

Modelar a tabela `unit_conversion`, que define, por combustível, fatores de conversão direcionais (`from_unit → to_unit`). A conversão é aplicada automaticamente no lançamento de consumo (SDD-110): `corrected_value = input_value × factor`.

## 2. Comportamento Esperado

### 2.1 Regras

- `unit_conversion` pertence obrigatoriamente a um `fuel` (`fuel_id`, `RESTRICT`).
- A conversão é **unidirecional**: representa a transformação de `from_unit` para `to_unit`. A conversão inversa, se necessária, deve ser cadastrada explicitamente.
- A combinação (`fuel_id`, `from_unit`, `to_unit`) deve ser única.
- `factor` é o multiplicador aplicado ao valor de entrada para obter o valor convertido.
- A exclusão de uma `unit_conversion` não é bloqueada: registros de emissão que a referenciam usam `SET NULL` em `emission_record.unit_conversion_id` (o histórico do valor convertido é preservado no próprio registro).

### 2.2 Fluxos Principais

1. CRUD de `unit_conversion`, informando `fuel_id`, `from_unit`, `to_unit` e `factor`.
2. Listagem filtrada por `fuel_id` e/ou `from_unit`.
3. Consulta de conversão aplicável durante o lançamento de consumo (SDD-110).

### 2.3 Fluxos Alternativos e de Erro

- Conversão duplicada por (`fuel_id`, `from_unit`, `to_unit`) → erro de integridade.
- Ausência de conversão (`from_unit → to_unit`) no momento do lançamento → erro 422 no lançamento (SDD-110/SDD-105).

## 3. Modelagem de Dados

### 3.1 Tabela `unit_conversion`

| Coluna | Tipo | Nullable | Constraints | Descrição |
|--------|------|----------|-------------|-----------|
| `id` | `Integer` | Não | PK | Identificador único. |
| `fuel_id` | `Integer` | Não | FK → `fuel.id`, `RESTRICT` | Combustível ao qual a conversão se aplica. |
| `from_unit` | `String` | Não | UK(`fuel_id`, `from_unit`, `to_unit`) | Unidade de origem. |
| `to_unit` | `String` | Não | UK(`fuel_id`, `from_unit`, `to_unit`) | Unidade de destino. |
| `factor` | `Float` | Não | — | Fator multiplicador (`origem → destino`). |

**Relacionamentos:**

- `fuel`: N:1 para `fuel`.
- `emission_records`: 1:N para `emission_record` (`SET NULL`).

## 4. API / Interface

### 4.1 Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/unit-conversions` | Lista conversões, com filtros opcionais `fuel_id` e `from_unit`. |
| GET | `/unit-conversions/{id}` | Retorna uma conversão. |
| POST | `/unit-conversions` | Cria uma conversão. |
| PUT | `/unit-conversions/{id}` | Atualiza uma conversão. |
| DELETE | `/unit-conversions/{id}` | Remove uma conversão. |

### 4.2 Schemas

```python
class UnitConversionBase(OrmBase):
    fuel_id: int
    from_unit: str
    to_unit: str
    factor: float

class UnitConversionResponse(UnitConversionBase):
    id: int
```

## 5. Indicações de Testes

- CRUD de `unit_conversion`.
- Filtros por `fuel_id` e `from_unit`.
- Unicidade de (`fuel_id`, `from_unit`, `to_unit`).
- Exclusão de conversão referenciada por `emission_record` → `SET NULL` (registro preservado).
- Aplicação correta do fator no lançamento de consumo (`corrected_value = input_value × factor`).

## 6. Critérios de Aceitação

- [ ] A tabela `unit_conversion` existe com colunas, constraints e relacionamentos descritos.
- [ ] Os endpoints de CRUD estão funcionais e suportam os filtros indicados.
- [ ] As conversões são unidirecionais e únicas por combustível e par de unidades.
- [ ] A exclusão de conversão aplica `SET NULL` em registros de emissão dependentes.

## 7. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md) — convenções e glossário.
- [SDD-004 — Equipamentos, Tipos e Combustíveis](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md) — tabela `fuel`.

## 8. Decisões de Design

- **Conversão unidirecional explícita:** evita ambiguidade de arredondamento e deixa claro o sentido da conversão; conversões inversas são cadastradas separadamente quando necessário.
- **`SET NULL` em registros dependentes:** preserva o registro de emissão e seu valor já convertido mesmo após a remoção da conversão, mantendo a auditabilidade.
- **Conversão por combustível:** o mesmo par de unidades pode ter fatores distintos por combustível (densidade/poder calorífico diferentes).

## 9. Exemplos

### 9.1 Criar conversão

```json
POST /unit-conversions
{
  "fuel_id": 1,
  "from_unit": "litros",
  "to_unit": "m3",
  "factor": 0.001
}
```

### 9.2 Conversão inversa

```json
POST /unit-conversions
{
  "fuel_id": 1,
  "from_unit": "m3",
  "to_unit": "litros",
  "factor": 1000.0
}
```

### 9.3 Aplicação no lançamento

```text
input_value  = 10.0
input_unit   = "GJ"
target_unit  = "m3"
factor       = 37.0
corrected_value = 10.0 × 37.0 = 370.0 m3
```

## 10. Histórico de Revisões

| Versão | Data | Autor | Descrição |
|--------|------|-------|-----------|
| 1.0 | 2026-06-15 | Equipe SDD | Criação inicial: modelagem de conversões de unidade. |
