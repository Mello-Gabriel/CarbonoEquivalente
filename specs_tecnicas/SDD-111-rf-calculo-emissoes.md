# SDD-111 — RF: Cálculo de Emissões de GEE

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-111 |
| Título | Cálculo de Emissões de GEE |
| Versão | 1.2 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O cálculo de emissões precisa ser auditável, confiável e alinhado ao workflow de governança. Registros ainda em preenchimento ou reprovados não devem entrar no inventário final. Além disso, o fator de emissão pode vir do molde (padrão) ou de um override por instância.

### 1.2 Solução

Cálculo manual e explícito do `EmissionRecord`, executado apenas quando o registro está no status `validated`. O sistema resolve o fator de emissão (override ou padrão do molde), converte unidades se necessário, aplica GWP e gera `EmissionResult` por gás.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

1. Apenas registros com `status = "validated"` podem ser calculados.
2. Resolver o fator de emissão aplicável para (`local_indicator_id`, `year`):
   - Buscar `LocalIndicatorEmissionFactor` específico da instância (`local_indicator_id`, `year`).
   - Se não existir, buscar `GlobalIndicatorDefaultEmissionFactor` do molde (`global_indicator_id`, `year`).
   - Se nenhum existir → 422.
3. Buscar `EmissionFactor` específico para o mês.
   - Se não existir, buscar fator anual (`month IS NULL`).
   - Se não existir → 422.
4. Limpar `EmissionResult` anteriores do registro.
5. Para cada gás em `EmissionFactorGas`:
   - Buscar `Gwp` para (`gas_id`, `ar_version`).
   - Se não existir, pular o gás.
   - Calcular `gas_emission = corrected_value × fe_value`.
   - Calcular `co2eq_emission = gas_emission × gwp_value`.
   - Inserir `EmissionResult`.
6. Atualizar `record.status = "calculated"` (transições permitidas: `validated → calculated`).
7. Retornar contagem de resultados gerados.

### 2.2 Restrições de Workflow

- `draft`, `filled`, `rejected` → cálculo bloqueado (422).
- `imported` → pode ser calculado apenas após passar por validação (`validated`).
- Período `locked` ou `closed` → cálculo permitido, mas sem alterar o registro original (apenas gera/atualiza resultados).

### 2.3 Fluxo Principal

```text
1. Usuário cria EmissionRecord
2. Sistema converte unidade se necessário
3. Preenchedor envia para validação
4. Validador aprova (status = validated)
5. Usuário clica "Calcular"
6. Sistema resolve fator: LocalIndicatorEmissionFactor (override) ou GlobalIndicatorDefaultEmissionFactor (padrão do molde)
7. Sistema busca EmissionFactor específico (mensal ou anual)
8. Sistema calcula emissão por gás
9. Sistema armazena EmissionResult e atualiza status
```

### 2.4 Fluxos Alternativos e de Erro

- **Registro não validado:** 422.
- **Sem associação fator/ano nem fator padrão do molde:** 422.
- **Sem fator mensal nem anual:** 422.
- **Gás sem GWP:** gás ignorado (pode gerar alerta).
- **Registro já calculado:** recalcular substitui resultados.

## 3. API / Interface

| Operação | Endpoint | Descrição |
|----------|----------|-----------|
| Calcular registro | `POST /emission-records/{id}/calculate` | Executa cálculo se `status = validated`. |
| Listar resultados | `GET /emission-records/{id}/results` | Retorna `EmissionResult` do registro. |
| Recalcular em lote | `POST /emission-records/batch-calculate` | Recebe lista de IDs e calcula os válidos. |

### 3.1 Schemas

- `CalculateResponse`: `{ "message": "...", "results_count": int }`.

## 4. Indicações de Testes

### 4.1 Testes de API

- Cálculo completo com conversão e múltiplos gases.
- Prioridade de override (`LocalIndicatorEmissionFactor`) sobre fator padrão do molde (`GlobalIndicatorDefaultEmissionFactor`).
- Herança do fator padrão do molde quando não há override.
- Cálculo bloqueado para `draft`, `filled`, `rejected`.
- Cálculo permitido para `validated`.
- Prioridade mensal sobre anual.
- Gás sem GWP é ignorado.
- Recálculo limpa resultados antigos.
- Erros 422 para associação/fator ausentes.

### 4.2 Testes de Consistência

- `EmissionResult` armazena `fe_value` e `gwp_value` no momento do cálculo.
- Resultados anteriores são removidos ao recalcular.

## 5. Critérios de Aceitação

- [ ] Cálculo gera resultados por gás.
- [ ] Override de instância tem prioridade sobre fator padrão do molde.
- [ ] Fator padrão do molde é usado quando não há override.
- [ ] Fator mensal tem prioridade sobre anual.
- [ ] Valores de fator e GWP são auditáveis em `EmissionResult`.
- [ ] Recálculo substitui resultados anteriores.
- [ ] Status do registro muda para "calculated".
- [ ] Apenas registros `validated` podem ser calculados.

## 6. Dependências

- SDD-000 — Introdução.
- SDD-007 — Fatores de Emissão.
- SDD-008 — Indicadores.
- SDD-009 — Registros e Resultados.
- SDD-010 — Views de Auditoria.
- SDD-011 — Usuários e Perfis.
- SDD-013 — Tarefas.
- SDD-017 — Períodos e Fechamento.

## 7. Decisões de Design

- **Cálculo manual:** dá controle ao usuário sobre quando executar o cálculo.
- **Herança de fator:** o cálculo prioriza o override por instância e usa o fator padrão do molde como fallback.
- **Cálculo somente após validação:** garante que apenas dados aprovados entrem no inventário.
- **Gás sem GWP ignorado:** comportamento atual para não quebrar fluxo; recomenda-se alerta.
- **Armazenamento de `fe_value` e `gwp_value`:** garante auditabilidade mesmo se os cadastros mestre forem alterados posteriormente.

## 8. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Cálculo de emissões com base apenas em LocalIndicatorEmissionFactor. |
| 1.1 | 2026-06-15 | Atualização para suportar herança de fator via GlobalIndicatorDefaultEmissionFactor do molde. |
| 1.2 | 2026-06-15 | Restrição de cálculo apenas para registros no status validated. |
