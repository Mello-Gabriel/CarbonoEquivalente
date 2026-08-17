# SDD-105 — RF: Cadastro de Combustíveis e Conversões de Unidade

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-105 |
| Título | RF: Cadastro de Combustíveis e Conversões de Unidade |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O consumo é informado em diversas unidades, mas o fator de emissão exige uma unidade específica. Sem o cadastro de combustíveis e de conversões de unidade, o lançamento de consumo não pode ser normalizado e o cálculo de emissões fica inviável ou inauditável.

### 1.2 Solução

Disponibilizar a gestão (CRUD) de combustíveis e de conversões de unidade (`from_unit → to_unit`, por combustível), e especificar como a conversão é **aplicada automaticamente** no lançamento de consumo. A escrita é restrita a perfis administrativos e ao mantenedor de dados acessórios.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- Apenas **administrador geral** e **mantenedor de dados acessórios** criam/editam/excluem combustíveis e conversões; demais perfis têm leitura.
- O combustível pertence a um tipo de equipamento e possui `default_unit` (unidade padrão).
- A conversão é **unidirecional** e única por (`fuel_id`, `from_unit`, `to_unit`); a conversão inversa, se necessária, é cadastrada separadamente.
- **Aplicação no lançamento (SDD-110):** ao criar um registro de consumo, se a `input_unit` for diferente da unidade alvo do fator/indicador (`indicator_unit`/`input_unit`), o sistema busca a conversão (`fuel_id`, `from_unit = input_unit`, `to_unit = unidade alvo`) e calcula `corrected_value = input_value × factor`, registrando a conversão usada. Se a conversão não existir, o lançamento retorna **422**.
- A exclusão de um combustível é bloqueada se houver conversões, fatores de emissão ou indicadores vinculados → 409.
- A exclusão de uma conversão não é bloqueada: registros que a referenciam recebem `SET NULL` (o valor já convertido é preservado).
- Operações de escrita geram evento de auditoria (SDD-015).

### 2.2 Fluxos Principais

#### Fluxo 1 — Cadastrar combustível
1. O usuário seleciona o tipo de equipamento e informa `name`, `default_unit` e `description`.
2. O sistema valida unicidade (por tipo) e persiste; audita.

#### Fluxo 2 — Cadastrar conversão
1. O usuário seleciona o combustível e informa `from_unit`, `to_unit` e `factor`.
2. O sistema valida unicidade e persiste; audita.

#### Fluxo 3 — Conversão no lançamento
1. Preenchedor lança consumo em `input_unit`.
2. O sistema determina a unidade alvo e, se necessário, aplica a conversão.
3. Persiste `corrected_value`, `corrected_unit` e `unit_conversion_id`.

### 2.3 Fluxos Alternativos e de Erro

- Conversão duplicada por (`fuel_id`, `from_unit`, `to_unit`) → 409/400.
- Conversão ausente no lançamento → 422 com mensagem indicando o par de unidades.
- Excluir combustível com dependências → 409.
- Entidade inexistente → 404; sem permissão → 403.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/fuels` | GET/POST | Lista (filtro `equipment_type_id`) / cria combustíveis. |
| `/fuels/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove combustível. |
| `/unit-conversions` | GET/POST | Lista (filtros `fuel_id`, `from_unit`) / cria conversões. |
| `/unit-conversions/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove conversão. |

### 3.2 Telas

- **Configuração > Ativos > Combustíveis:** grade com tipo de equipamento, nome, unidade padrão.
- **Configuração > Ativos > Conversões de Unidade:** grade com combustível, de/para e fator; filtros por combustível e unidade de origem.
- Ações de escrita restritas aos perfis autorizados; ordenação e modal de erro.

### 3.3 Schemas

- `FuelBase`: `equipment_type_id`, `name`, `default_unit?`, `description?`.
- `UnitConversionBase`: `fuel_id`, `from_unit`, `to_unit`, `factor`.

## 4. Indicações de Testes

- CRUD de combustíveis e conversões; filtros indicados.
- Unicidade de combustível (por tipo) e de conversão (por par de unidades).
- Lançamento com `input_unit = unidade alvo` → sem conversão; com unidade diferente e conversão cadastrada → `corrected_value` correto; sem conversão → 422.
- Excluir combustível com dependências → 409; excluir conversão referenciada → `SET NULL`.
- Sem permissão → 403; escrita auditada.

## 5. Critérios de Aceitação

- [ ] CRUD de combustíveis e conversões disponível para administrador geral e mantenedor de dados acessórios.
- [ ] Conversões são unidirecionais e únicas por combustível e par de unidades.
- [ ] A conversão é aplicada automaticamente no lançamento, com 422 quando ausente.
- [ ] Exclusões respeitam bloqueios/`SET NULL`; operações auditadas.

## 6. Dependências

- [SDD-004 — Modelagem de Equipamentos, Tipos e Combustíveis](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md)
- [SDD-005 — Modelagem de Conversões de Unidade](./SDD-005-modelagem-conversoes-unidade.md)
- [SDD-110 — RF: Lançamento de Consumo e Workflow de Validação](./SDD-110-rf-lancamento-consumo.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Conversão unidirecional explícita:** evita ambiguidade; conversões inversas são cadastradas à parte.
- **Conversão por combustível:** o mesmo par de unidades pode ter fatores distintos por combustível.
- **Falha explícita (422) na ausência de conversão:** força o cadastro correto antes do lançamento, evitando valores inconsistentes no inventário.

## 8. Exemplos

### 8.1 Criar conversão

```http
POST /unit-conversions
Content-Type: application/json

{
  "fuel_id": 1,
  "from_unit": "litros",
  "to_unit": "m3",
  "factor": 0.001
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do cadastro de combustíveis e conversões, incluindo a aplicação automática da conversão no lançamento. |
