# SDD-110 — RF: Lançamento de Consumo e Workflow de Validação

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-110 |
| Título | RF: Lançamento de Consumo e Workflow de Validação |
| Versão | 2.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

> **Harmonização (ver [SDD-000 §7.5/§7.6](./SDD-000-introducao.md)):** os campos do `emission_record` seguem a modelagem canônica da [SDD-009](./SDD-009-modelagem-registros-resultados.md): `input_value`/`input_unit`, `corrected_value`/`corrected_unit`, `unit_conversion_id`, `ar_version`, `status`, `source_type` e campos de workflow `submitted_*`, `validated_*`, `rejected_*`. O resultado de CO₂e fica em `emission_result` (SDD-009/SDD-111), não no registro.

## 1. Contexto e Motivação

### 1.1 Dor

O lançamento de registros de consumo (`EmissionRecord`) é o núcleo do inventário, mas precisa de controles de workflow e governança:

- Estados claros do registro (rascunho, preenchido, validado, reprovado, importado).
- Segregação de funções: quem preenche não valida o próprio registro.
- Registros importados automaticamente não devem ser editados manualmente.
- Períodos fechados/travados não podem receber alterações.
- Reprovações exigem comentário e geram notificação.
- Lançamento restrito ao ano corrente, em meses já concluídos, dentro de uma janela.

### 1.2 Solução

Workflow completo de preenchimento → envio → validação/reprovação, com conversão automática de unidade na criação, segregação de funções, imutabilidade de registros importados e bloqueio por período/janela.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### Estados do Registro (`status`)

| Estado | Significado | Permite edição |
|--------|-------------|----------------|
| `draft` | Rascunho em edição pelo preenchedor. | Sim |
| `filled` | Preenchido e enviado para validação. | Não |
| `validated` | Aprovado pelo validador. | Não |
| `calculated` | Calculado (após validação) — ver [SDD-111](./SDD-111-rf-calculo-emissoes.md). | Não |
| `rejected` | Reprovado; aguarda correção. | Sim (preenchedor) |
| `imported` | Criado por importação automática (DW). | Não |

Transições e enum canônicos em [SDD-009 §2.2](./SDD-009-modelagem-registros-resultados.md) e [SDD-000 §7.6](./SDD-000-introducao.md).

#### Conversão Automática de Unidade (na criação)

- Ao criar um registro, se `input_unit` for diferente da unidade-alvo do fator/indicador, o sistema busca a conversão (combustível, `from_unit = input_unit`, `to_unit = unidade-alvo`) e calcula `corrected_value = input_value × factor`, gravando `corrected_unit` e `unit_conversion_id`.
- Se a conversão necessária não existir → **422** (ver SDD-005/SDD-105).
- Se `input_unit` já for a unidade-alvo, `corrected_value = input_value`.

#### Origem do Registro (`source_type`)

- `manual`: criado pela interface/API; inicia em `draft`.
- `automated`: criado por importação do DW (SDD-121); inicia em `imported`, imutável (não permite `PUT`/`DELETE`/`submit`/`reject`); validação via fluxo de importação (`imported → validated`).

#### Segregação de Responsabilidades

- `submitted_by` identifica quem preencheu/enviou; `validated_by`/`rejected_by` quem validou/reprovou.
- **Quem preenche não valida:** o sistema bloqueia `validate`/`reject` quando o executor é o `submitted_by` do registro (403). O mesmo usuário pode ter ambas as permissões em indicadores distintos.

#### Envio para Validação (`draft → filled`)

- Disponível apenas para `draft`, pelo preenchedor responsável.
- Define `status = filled`, `submitted_at = now()`, `submitted_by`.
- Pode notificar os validadores do `LocalIndicator` (SDD-018/SDD-123).

#### Aprovação (`filled → validated`)

- Por usuário com permissão de validação e vínculo ao `LocalIndicator`/BU.
- Define `status = validated`, `validated_at`, `validated_by`; limpa campos de rejeição.

#### Reprovação (`filled → rejected`)

- Exige `rejection_reason` (mínimo 10 caracteres).
- Define `status = rejected`, `rejected_at`, `rejected_by`, `rejection_reason`; disponibiliza o registro para correção pelo preenchedor.
- Notifica o `submitted_by` (SDD-018/SDD-123).

#### Janela e Período de Lançamento

- Só é permitido lançar para o **ano corrente, em meses já concluídos** (até o último mês fechado); não se lança mês futuro → **422**.
- A janela ideal de preenchimento é a 2ª–3ª semana do mês; fora dela, em período `open`, o lançamento é permitido mas **sinalizado** como fora do prazo (alerta/registro).
- Não é permitido criar/editar/excluir registro em `reporting_period` com status `closed` ou `locked`, nem em ano anterior a um ano travado → **409** (ver SDD-017/SDD-122).

### 2.2 Fluxos Principais

#### Fluxo 1 — Preenchimento e Aprovação
1. Preenchedor cria `EmissionRecord` em `draft` (conversão de unidade aplicada).
2. Anexa evidências (SDD-119) e envia para validação (`submit`).
3. Sistema muda para `filled` e notifica validadores.
4. Validador aprova (`validate`) → `validated`.
5. Cálculo de emissões (SDD-111) → `calculated`.

#### Fluxo 2 — Reprovação
1. Validador reprova (`reject`) com `rejection_reason` → `rejected`; notifica o preenchedor.
2. Preenchedor corrige (volta a `draft`) e reenvia.

#### Fluxo 3 — Importação Automática
1. DW cria registro `imported` (SDD-121), imutável; validação pelo fluxo de importação.

### 2.3 Fluxos de Erro

- Editar registro `filled`/`validated`/`calculated`/`imported` → 409.
- Validar/reprovar registro fora de `filled` → 409.
- Validar/reprovar o próprio registro preenchido → 403.
- Reprovar sem `rejection_reason` ou com menos de 10 caracteres → 422.
- Lançar mês futuro ou de outro ano → 422.
- Conversão de unidade inexistente → 422.
- Período `closed`/`locked` ou ano anterior travado → 409.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/emission-records` | GET | Lista. Filtros: `local_indicator_id`, `reporting_period_id`, `year`, `month`, `status`, `source_type`, `submitted_by`, `validated_by`. |
| `/emission-records` | POST | Cria registro `draft` (conversão automática; período aberto). |
| `/emission-records/{id}` | GET | Detalha o registro (resultados e evidências). |
| `/emission-records/{id}` | PUT | Atualiza registro `draft` ou `rejected`. |
| `/emission-records/{id}` | DELETE | Remove registro `draft` ou `rejected` (período aberto). |
| `/emission-records/{id}/submit` | POST | `draft → filled`. |
| `/emission-records/{id}/validate` | POST | `filled → validated`. |
| `/emission-records/{id}/reject` | POST | `filled → rejected` (requer `rejection_reason`). |
| `/emission-records/{id}/calculate` | POST | Cálculo (SDD-111); `validated → calculated`. |
| `/emission-records/{id}/history` | GET | Histórico de transições (via auditoria — SDD-120). |

### 3.2 Schemas (canônicos — SDD-009)

#### EmissionRecordCreate

```json
{
  "local_indicator_id": 42,
  "reporting_period_id": 7,
  "year": 2026,
  "month": 5,
  "input_value": 1250.5,
  "input_unit": "litros",
  "ar_version": "AR5"
}
```

#### EmissionRecordResponse

```json
{
  "id": 123,
  "local_indicator_id": 42,
  "reporting_period_id": 7,
  "year": 2026,
  "month": 5,
  "input_value": 1250.5,
  "input_unit": "litros",
  "corrected_value": 1.2505,
  "corrected_unit": "m3",
  "unit_conversion_id": 5,
  "ar_version": "AR5",
  "status": "validated",
  "source_type": "manual",
  "submitted_at": "2026-06-10T10:30:00Z",
  "submitted_by": 5,
  "validated_at": "2026-06-12T14:22:00Z",
  "validated_by": 8,
  "rejected_at": null,
  "rejected_by": null,
  "rejection_reason": null,
  "created_at": "2026-06-09T09:00:00Z",
  "updated_at": "2026-06-12T14:22:00Z"
}
```

#### RejectRequest

```json
{ "rejection_reason": "Fator de emissão incorreto; usar o fator atualizado de 2026." }
```

### 3.3 Telas

- **Lista de Lançamentos:** período, indicador, BU, consumo informado/convertido, status, preenchedor, validador; filtros e ações por linha conforme status/permissão.
- **Tela de Preenchimento:** campos de consumo (`input_value`/`input_unit`), evidências (SDD-119), "Salvar Rascunho" e "Enviar para Validação" (apenas `draft`); alerta de janela quando fora do prazo.
- **Tela de Validação:** resumo do registro, evidências e resultado; "Aprovar" e "Reprovar" (comentário obrigatório); ação bloqueada quando o validador é o preenchedor.

## 4. Indicações de Testes

- Conversão automática na criação (com e sem conversão; ausência → 422).
- Transições `draft→filled→validated`; `filled→rejected→draft→filled→validated`.
- `validated`/`calculated`/`imported` não editáveis → 409.
- Validar o próprio registro → 403; reprovar sem motivo válido → 422.
- Lançar mês futuro/outro ano → 422; janela fora do prazo → permitido com alerta.
- Período `closed`/`locked` → 409.
- Registro `imported` imutável.
- Notificações de envio/reprovação (SDD-123).

## 5. Critérios de Aceitação

- [ ] `EmissionRecord` usa os campos canônicos da SDD-009 (incl. `input_value`/`corrected_value`/`source_type`).
- [ ] Conversão de unidade aplicada na criação; ausência retorna 422.
- [ ] Estados e transições conforme SDD-009/SDD-000.
- [ ] Quem preenche não valida o próprio registro.
- [ ] Registros `validated`/`calculated`/`imported` não são editáveis nem excluíveis.
- [ ] Lançamento restrito a ano corrente/meses passados; fora da janela é sinalizado.
- [ ] Períodos `closed`/`locked` e anos travados bloqueiam alterações.
- [ ] Reprovação exige `rejection_reason`; notificações disparadas quando configuradas.

## 6. Dependências

- [SDD-005 — Conversões de Unidade](./SDD-005-modelagem-conversoes-unidade.md)
- [SDD-008 — Indicadores](./SDD-008-modelagem-indicadores.md)
- [SDD-009 — Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-012 — Associações Usuário-BU e Usuário-LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)
- [SDD-014 — Evidências](./SDD-014-modelagem-evidencias.md)
- [SDD-017 — Períodos e Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md)
- [SDD-111 — Cálculo de Emissões](./SDD-111-rf-calculo-emissoes.md)
- [SDD-123 — Notificações por E-mail](./SDD-123-rf-notificacoes-email.md)

## 7. Decisões de Design

- **Campos canônicos da SDD-009:** elimina a divergência anterior (`quantity`/`co2e_value`/`is_imported`); o CO₂e vive em `emission_result`.
- **Conversão na criação:** normaliza o valor para a unidade do fator, preservando o valor informado e a conversão usada.
- **Segregação na ação:** "quem preenche não valida" é checado na execução.
- **`imported` imutável:** registros automáticos não entram no workflow manual.
- **Janela + ano corrente/meses passados:** alinhado à Descrição de funcionalidades; lançamentos fora da janela são permitidos porém sinalizados.

## 8. Exemplos

### 8.1 Criar rascunho (com conversão)

```http
POST /emission-records
Content-Type: application/json

{ "local_indicator_id": 42, "reporting_period_id": 7, "year": 2026, "month": 5,
  "input_value": 1250.5, "input_unit": "litros", "ar_version": "AR5" }
```

### 8.2 Enviar para validação

```http
POST /emission-records/123/submit
```

### 8.3 Reprovar

```http
POST /emission-records/123/reject
Content-Type: application/json

{ "rejection_reason": "Fator de emissão desatualizado; usar valor de 2026." }
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Lançamento de consumo e conversão de unidades. |
| 1.2 | 2026-06-15 | Workflow de preenchimento/validação/reprovação; registros importados; bloqueio por período. |
| 2.0 | 2026-06-15 | Harmonização (SDD-000 §7): campos do `EmissionRecord` alinhados à SDD-009 (`input_value`/`corrected_value`/`source_type`/`submitted_*`); endpoint `submit`; estado `calculated`; regra de ano corrente/meses passados e janela de preenchimento. |
