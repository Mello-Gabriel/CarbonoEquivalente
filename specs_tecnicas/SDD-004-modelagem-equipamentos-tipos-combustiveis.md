# SDD-004 — Modelagem de Equipamentos, Tipos e Combustíveis

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-004 |
| Título | Modelagem de Equipamentos, Tipos e Combustíveis |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE precisa representar as fontes físicas de emissão (equipamentos) e os insumos energéticos (combustíveis) de forma estruturada. Sem uma modelagem dedicada:

- Não é possível agrupar equipamentos por tipo e por tecnologia aplicada.
- Combustíveis ficam desvinculados das unidades de medida e dos fatores de emissão.
- Indicadores (`GlobalIndicator`) e instâncias operacionais (`LocalIndicator`) não conseguem referenciar equipamentos e combustíveis de forma consistente.
- A exclusão de tipos, equipamentos ou combustíveis pode corromper referências históricas de fatores de emissão e registros de consumo.

### 1.2 Solução

Criar três entidades hierárquicas:

- **`equipment_type`**: classificação de equipamentos vinculada obrigatoriamente a uma **tecnologia** (`technology`).
- **`equipment`**: ativo físico ou lógico vinculado obrigatoriamente a um **tipo de equipamento** (`equipment_type`).
- **`fuel`**: insumo energético vinculado obrigatoriamente a um **tipo de equipamento** (`equipment_type`), com unidade padrão opcional.

Essa estrutura permite montar a cadeia `Tecnologia → Tipo de Equipamento → Equipamento/Combustível`, usada posteriormente na definição de indicadores e fatores de emissão.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### EquipmentType

- Pertence obrigatoriamente a uma `Technology` (`technology_id`).
- `name` é único no sistema.
- `description` é opcional.
- A exclusão de um `EquipmentType` é bloqueada se existirem:
  - `Equipment` vinculados;
  - `Fuel` vinculados.
- A exclusão de uma `Technology` referenciada é impedida pelo banco (`RESTRICT`).

#### Equipment

- Pertence obrigatoriamente a um `EquipmentType` (`equipment_type_id`).
- `code` deve ser único dentro do mesmo tipo de equipamento (`UniqueConstraint("equipment_type_id", "code")`).
- `name` é obrigatório.
- `description` é opcional.
- A exclusão de um `Equipment` é bloqueada se existirem `GlobalIndicator` vinculados.
- A exclusão de um `EquipmentType` referenciado é impedida pelo banco (`RESTRICT`).

#### Fuel

- Pertence obrigatoriamente a um `EquipmentType` (`equipment_type_id`).
- `name` deve ser único dentro do mesmo tipo de equipamento (`UniqueConstraint("name", "equipment_type_id")`).
- `default_unit` é opcional e representa a unidade de medida padrão do combustível.
- `description` é opcional.
- A exclusão de um `Fuel` é bloqueada se existirem:
  - `UnitConversion` vinculadas;
  - `EmissionFactor` vinculados;
  - `GlobalIndicator` vinculados.
- A exclusão de um `EquipmentType` referenciado é impedida pelo banco (`RESTRICT`).

### 2.2 Fluxos Principais

1. **Cadastro de tipo de equipamento**: o usuário informa tecnologia, nome e, opcionalmente, descrição. O sistema valida a unicidade do nome.
2. **Cadastro de equipamento**: o usuário informa tipo de equipamento, código e nome. O sistema valida a unicidade do código dentro do tipo.
3. **Cadastro de combustível**: o usuário informa tipo de equipamento, nome, unidade padrão opcional e descrição. O sistema valida a unicidade do nome dentro do tipo.
4. **Atualização**: os campos editáveis são `technology_id`, `name` e `description` (`EquipmentType`); `equipment_type_id`, `code`, `name` e `description` (`Equipment`); e `equipment_type_id`, `name`, `default_unit` e `description` (`Fuel`).
5. **Exclusão**: o sistema verifica dependências e retorna erro `409 Conflict` caso existam registros dependentes.

### 2.3 Fluxos de Erro

- Tentativa de cadastrar `EquipmentType` com `name` duplicado → `400 Bad Request`.
- Tentativa de cadastrar `Equipment` com (`equipment_type_id`, `code`) duplicado → `400 Bad Request`.
- Tentativa de cadastrar `Fuel` com (`equipment_type_id`, `name`) duplicado → `400 Bad Request`.
- Tentativa de excluir `EquipmentType` com `Equipment` ou `Fuel` vinculados → `409 Conflict`.
- Tentativa de excluir `Equipment` com `GlobalIndicator` vinculado → `409 Conflict`.
- Tentativa de excluir `Fuel` com `UnitConversion`, `EmissionFactor` ou `GlobalIndicator` vinculados → `409 Conflict`.
- Referência a `Technology` ou `EquipmentType` inexistente em operações de criação/atualização → `400 Bad Request`.

## 3. Modelagem de Dados

### 3.1 Tabela `equipment_type`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `technology_id` | `Integer` | Sim | FK → `technology.id`, `RESTRICT` | Tecnologia à qual o tipo de equipamento pertence. |
| `name` | `String` | Sim | `UNIQUE`, não nulo | Nome único do tipo de equipamento. |
| `description` | `String` | Não | nullable | Descrição opcional. |

**Constraints adicionais:**
- `UNIQUE` em `name`.

**Relacionamentos:**
- `technology` → `Technology` (N:1).
- `fuels` → `Fuel` (1:N, `RESTRICT`).
- `equipment` → `Equipment` (1:N, `RESTRICT`).

### 3.2 Tabela `equipment`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `equipment_type_id` | `Integer` | Sim | FK → `equipment_type.id`, `RESTRICT` | Tipo de equipamento ao qual o equipamento pertence. |
| `code` | `String` | Sim | não nulo | Código do equipamento (único por tipo). |
| `name` | `String` | Sim | não nulo | Nome descritivo do equipamento. |
| `description` | `String` | Não | nullable | Descrição opcional. |

**Constraints adicionais:**
- `UniqueConstraint("equipment_type_id", "code")`.

**Relacionamentos:**
- `equipment_type` → `EquipmentType` (N:1).
- `global_indicators` → `GlobalIndicator` (1:N, `RESTRICT`).

### 3.3 Tabela `fuel`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `equipment_type_id` | `Integer` | Sim | FK → `equipment_type.id`, `RESTRICT` | Tipo de equipamento ao qual o combustível está vinculado. |
| `name` | `String` | Sim | não nulo | Nome do combustível (único por tipo de equipamento). |
| `default_unit` | `String` | Não | nullable | Unidade de medida padrão do combustível. |
| `description` | `String` | Não | nullable | Descrição opcional. |

**Constraints adicionais:**
- `UniqueConstraint("name", "equipment_type_id")`.

**Relacionamentos:**
- `equipment_type` → `EquipmentType` (N:1).
- `unit_conversions` → `UnitConversion` (1:N, `RESTRICT`).
- `emission_factors` → `EmissionFactor` (1:N, `RESTRICT`).
- `global_indicators` → `GlobalIndicator` (1:N, `RESTRICT`).

### 3.4 Diagrama Conceitual

```text
+----------------+
|   Technology   |
+----------------+
        | 1:N
        v
+----------------+
| EquipmentType  |
+----------------+
        | 1:N
        |----------------+
        v                v
+----------------+  +----------------+
|   Equipment    |  |     Fuel       |
+----------------+  +----------------+
        |                | 1:N
        | 1:N            v
        |          +----------------+
        |          | UnitConversion |
        |          +----------------+
        |
        v
+----------------+
|   GlobalIndicator    |
+----------------+
```

## 4. API / Interface

### 4.1 Endpoints de `EquipmentType`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/equipment-types` | Lista tipos de equipamento. Suporta filtro opcional por `technology_id`. |
| `GET` | `/equipment-types/{id}` | Retorna um tipo de equipamento pelo ID. |
| `POST` | `/equipment-types` | Cria um novo tipo de equipamento. |
| `PUT` | `/equipment-types/{id}` | Atualiza um tipo de equipamento existente. |
| `DELETE` | `/equipment-types/{id}` | Remove um tipo de equipamento, desde que não tenha equipamentos ou combustíveis vinculados. |

### 4.2 Endpoints de `Equipment`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/equipment` | Lista equipamentos. Suporta filtro opcional por `equipment_type_id`. |
| `GET` | `/equipment/{id}` | Retorna um equipamento pelo ID. |
| `POST` | `/equipment` | Cria um novo equipamento. |
| `PUT` | `/equipment/{id}` | Atualiza um equipamento existente. |
| `DELETE` | `/equipment/{id}` | Remove um equipamento, desde que não tenha indicadores vinculados. |

### 4.3 Endpoints de `Fuel`

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/fuels` | Lista combustíveis. Suporta filtro opcional por `equipment_type_id`. |
| `GET` | `/fuels/{id}` | Retorna um combustível pelo ID. |
| `POST` | `/fuels` | Cria um novo combustível. |
| `PUT` | `/fuels/{id}` | Atualiza um combustível existente. |
| `DELETE` | `/fuels/{id}` | Remove um combustível, desde que não tenha conversões, fatores de emissão ou indicadores vinculados. |

### 4.4 Schemas de Validação (API)

#### EquipmentTypeBase

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `technology_id` | `int` | Sim | ID da tecnologia. |
| `name` | `str` | Sim | Nome único do tipo de equipamento. |
| `description` | `str \| None` | Não | Descrição opcional. |

#### EquipmentTypeResponse

Herdade `EquipmentTypeBase` e adiciona:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador interno. |

#### EquipmentBase

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `equipment_type_id` | `int` | Sim | ID do tipo de equipamento. |
| `code` | `str` | Sim | Código do equipamento. |
| `name` | `str` | Sim | Nome do equipamento. |
| `description` | `str \| None` | Não | Descrição opcional. |

#### EquipmentResponse

Herdade `EquipmentBase` e adiciona:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador interno. |

#### FuelBase

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `equipment_type_id` | `int` | Sim | ID do tipo de equipamento. |
| `name` | `str` | Sim | Nome do combustível. |
| `default_unit` | `str \| None` | Não | Unidade de medida padrão. |
| `description` | `str \| None` | Não | Descrição opcional. |

#### FuelResponse

Herdade `FuelBase` e adiciona:

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id` | `int` | Identificador interno. |

## 5. Indicações de Testes

### 5.1 Testes Unitários

- Criação de `EquipmentType` com dados válidos.
- Criação de `EquipmentType` com `name` duplicado deve falhar.
- Criação de `Equipment` com (`equipment_type_id`, `code`) duplicado deve falhar.
- Criação de `Fuel` com (`equipment_type_id`, `name`) duplicado deve falhar.
- Criação de `Fuel` sem `equipment_type_id` deve falhar.

### 5.2 Testes de Integração

- CRUD completo via endpoints para `EquipmentType`, `Equipment` e `Fuel`.
- Filtros `GET /equipment-types?technology_id={id}`, `GET /equipment?equipment_type_id={id}` e `GET /fuels?equipment_type_id={id}` retornam apenas os registros do pai informado.
- Exclusão de `EquipmentType` com `Equipment` ou `Fuel` vinculados retorna `409 Conflict`.
- Exclusão de `Equipment` com `GlobalIndicator` vinculado retorna `409 Conflict`.
- Exclusão de `Fuel` com `UnitConversion`, `EmissionFactor` ou `GlobalIndicator` vinculados retorna `409 Conflict`.

### 5.3 Edge Cases

- Tentativa de criar `EquipmentType`, `Equipment` ou `Fuel` referenciando `Technology` ou `EquipmentType` inexistentes.
- Atualização de `Equipment` alterando `equipment_type_id` e `code` para uma combinação já existente.
- Atualização de `Fuel` alterando `equipment_type_id` e `name` para uma combinação já existente.
- Exclusão de `Technology` com `EquipmentType` vinculado deve ser bloqueada pelo banco (`RESTRICT`).

## 6. Critérios de Aceitação

- [ ] As tabelas `equipment_type`, `equipment` e `fuel` são criadas conforme a modelagem descrita.
- [ ] Os endpoints REST para as três entidades respondem corretamente.
- [ ] A unicidade de `name` em `equipment_type` é garantida.
- [ ] A unicidade de `code` por tipo de equipamento em `equipment` é garantida.
- [ ] A unicidade de `name` por tipo de equipamento em `fuel` é garantida.
- [ ] As exclusões respeitam as regras de restrição e retornam mensagens em português.
- [ ] Os schemas de validação da API refletem fielmente o modelo de dados.

## 7. Dependências

- [SDD-003 — Modelagem de Atividades e Tecnologias](./SDD-003-modelagem-atividades-tecnologias.md): `equipment_type.technology_id` depende de `technology`.
- [SDD-005 — Modelagem de Conversões de Unidade](./SDD-005-modelagem-conversoes-unidade.md): `fuel` é referenciado por `unit_conversion`.
- [SDD-007 — Modelagem de Fatores de Emissão](./SDD-007-modelagem-fatores-emissao.md): `fuel` é referenciado por `emission_factor`.
- [SDD-008 — Modelagem de Indicadores](./SDD-008-modelagem-indicadores.md): `equipment` e `fuel` são referenciados por `global_indicator`.

## 8. Decisões de Design

- **Hierarquia `Technology → EquipmentType → Equipment/Fuel`:** a classificação dos ativos é feita em três níveis, permitindo reaproveitar tipos e combustíveis entre equipamentos de uma mesma tecnologia.
- **`Fuel` vinculado a `EquipmentType`:** o combustível é classificado pelo tipo de equipamento que o consome, refletindo a modelagem do domínio de emissões.
- **Restrição de exclusão via aplicação:** embora o banco já utilize `RESTRICT` nas FKs, a API executa uma verificação manual de dependências para retornar mensagens de erro detalhadas em português.
- **Soft delete não aplicado:** as exclusões são físicas, conforme decisão transversal do sistema.
- **Mensagens em português:** exclusões bloqueadas retornam mensagens em português; erros genéricos de validação do framework de API/ORM permanecem em inglês.

## 9. Exemplos

### 9.1 Criação de Tipo de Equipamento

```json
POST /equipment-types
{
  "technology_id": 5,
  "name": "Caldeiras",
  "description": "Equipamentos de geração de vapor"
}
```

Resposta:

```json
{
  "id": 3,
  "technology_id": 5,
  "name": "Caldeiras",
  "description": "Equipamentos de geração de vapor"
}
```

### 9.2 Criação de Equipamento

```json
POST /equipment
{
  "equipment_type_id": 3,
  "code": "CALD_001",
  "name": "Caldeira da Linha 1",
  "description": "Caldeira a lenha da linha de produção 1"
}
```

Resposta:

```json
{
  "id": 12,
  "equipment_type_id": 3,
  "code": "CALD_001",
  "name": "Caldeira da Linha 1",
  "description": "Caldeira a lenha da linha de produção 1"
}
```

### 9.3 Criação de Combustível

```json
POST /fuels
{
  "equipment_type_id": 3,
  "name": "Lenha",
  "default_unit": "m³",
  "description": "Biomassa lenhosa para queima"
}
```

Resposta:

```json
{
  "id": 8,
  "equipment_type_id": 3,
  "name": "Lenha",
  "default_unit": "m³",
  "description": "Biomassa lenhosa para queima"
}
```

### 9.4 Erro de Exclusão

```json
DELETE /equipment-types/3
```

Resposta (HTTP 409):

```json
{
  "detail": "Não é possível excluir 'Caldeiras': possui equipamentos (1 registro(s): \"Caldeira da Linha 1\") e combustíveis (1 registro(s): \"Lenha\") vinculado(s). Remova ou reatribua antes de excluir."
}
```

## 10. Histórico de Revisões

| Versão | Data | Autor | Alterações |
|--------|------|-------|------------|
| 1.0 | 2026-06-15 | — | Criação inicial da especificação. |
