# SDD-017 — Modelagem de Períodos e Fechamento Anual

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-017 |
| Título | Modelagem de Períodos e Fechamento Anual |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Sem controle explícito de períodos, qualquer usuário pode alterar registros de consumo e resultados de emissão de meses ou anos anteriores a qualquer momento. Isso quebra a auditabilidade do inventário de GEE, dificulta o fechamento contábil anual e impede a definição de uma janela segura de preenchimento dos dados operacionais.

### 1.2 Solução

Criar duas entidades:

- **`reporting_period`**: controle mensal do ciclo de reporte, com status `open`, `closed` ou `locked`, datas de abertura/fechamento e identificação de quem fechou.
- **`annual_closure`**: registro do fechamento anual, que bloqueia alterações em todos os meses daquele ano e em anos anteriores já encerrados.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### ReportingPeriod

- A combinação (`year`, `month`) deve ser única.
- `year` e `month` são obrigatórios; `month` deve estar entre 1 e 12.
- `status` é obrigatório e pode ser `"open"`, `"closed"` ou `"locked"`.
- `opened_at` é preenchido quando o período é criado ou reaberto.
- `closed_at` e `closed_by` são preenchidos quando o período é fechado.
- Um período `"open"` permite criação, edição e exclusão de `EmissionRecord`.
- Um período `"closed"` bloqueia criação, edição e exclusão de `EmissionRecord`; apenas leitura e reabertura são permitidas.
- Um período `"locked"` é definitivamente fechado: não pode ser reaberto nem ter seus dados alterados.
- A transição `"open" → "closed"` é permitida.
- A transição `"closed" → "locked"` é permitida.
- A transição `"closed" → "open"` é permitida (reabertura).
- A transição `"locked" → qualquer outro status` é proibida.
- Não é possível excluir um período com status `"closed"` ou `"locked"`.

#### AnnualClosure

- Representa o fechamento de um ano civil completo.
- O campo `year` é obrigatório e único.
- `status` pode ser `"closed"` ou `"locked"`.
- Ao fechar um ano (`status = "closed"`), todos os `ReportingPeriod` daquele ano que ainda estejam `"open"` são automaticamente fechados.
- Ao travar um ano (`status = "locked"`), todos os `ReportingPeriod` daquele ano são travados e o ano não pode mais ser reaberto.
- Anos anteriores a um ano `"locked"` também não podem ser reabertos, mesmo que ainda estejam apenas `"closed"`.
- `EmissionRecord` só pode ser criado/editado/excluído se o ano/mês correspondente estiver `"open"` e se não houver `AnnualClosure` com `status = "locked"` para aquele ano ou anos anteriores.

#### Janela de Preenchimento

- O preenchimento dos dados operacionais é controlado entre a 2ª e a 3ª semana do mês de referência.
- Fora dessa janela, registros novos ainda podem ser criados se o período estiver `"open"`, mas o sistema deve emitir alerta/documentar que o lançamento está fora do prazo ideal.
- A validação estrita da janela pode ser desconsiderada para usuários administrativos (regra futura, hoje não implementada).

### 2.2 Fluxos

#### Abertura de Período

1. Recebe `year` e `month`.
2. Verifica se já existe registro para o par.
3. Cria com `status = "open"` e `opened_at = now()`.

#### Fechamento Mensal

1. Recebe identificador do `ReportingPeriod` e opcionalmente `closed_by`.
2. Verifica se o período está `"open"`.
3. Atualiza `status = "closed"`, `closed_at = now()` e `closed_by`.

#### Trava Mensal

1. Recebe identificador do `ReportingPeriod`.
2. Verifica se o período está `"closed"`.
3. Atualiza `status = "locked"`.

#### Fechamento Anual

1. Recebe `year` e opcionalmente `closed_by`.
2. Cria ou atualiza `AnnualClosure` com `status = "closed"`.
3. Fecha todos os `ReportingPeriod` do ano que ainda estejam `"open"`.

#### Trava Anual

1. Recebe identificador do `AnnualClosure`.
2. Atualiza `status = "locked"`.
3. Trava todos os `ReportingPeriod` do ano.

### 2.3 Erros

- Tentar criar `ReportingPeriod` duplicado por (`year`, `month`) → 422.
- Tentar editar `EmissionRecord` em período `"closed"` ou `"locked"` → 409.
- Tentar editar `EmissionRecord` em ano anterior a um ano travado → 409.
- Tentar reabrir período `"locked"` → 409.
- Tentar excluir período `"closed"` ou `"locked"` → 409.
- Tentar travar ano sem que todos os seus períodos estejam pelo menos `"closed"` → 422.

## 3. Modelagem de Dados

### 3.1 Tabela `reporting_period`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `year` | `Integer` | Sim | não nulo | Ano de referência. |
| `month` | `Integer` | Sim | não nulo | Mês de referência (1–12). |
| `status` | `String` | Sim | default="open" | Status: open/closed/locked. |
| `opened_at` | `DateTime` | Não | nullable | Data/hora de abertura. |
| `closed_at` | `DateTime` | Não | nullable | Data/hora de fechamento. |
| `closed_by` | `Integer` | Não | FK → `user.id`, `SET NULL` | Usuário que fechou o período. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Atualização. |

**Constraints adicionais:**
- `UniqueConstraint("year", "month")`.
- Check constraint: `month BETWEEN 1 AND 12`.
- Check constraint: `status IN ('open', 'closed', 'locked')`.

**Relacionamentos:**
- Nenhum relacionamento direto; a integridade com `EmissionRecord` é verificada pela API via (`year`, `month`).

### 3.2 Tabela `annual_closure`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `year` | `Integer` | Sim | UNIQUE, não nulo | Ano de referência. |
| `status` | `String` | Sim | default="closed" | Status: closed/locked. |
| `closed_at` | `DateTime` | Não | nullable | Data/hora do fechamento anual. |
| `locked_at` | `DateTime` | Não | nullable | Data/hora da trava anual. |
| `closed_by` | `Integer` | Não | FK → `user.id`, `SET NULL` | Usuário que fechou/travou o ano. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Atualização. |

**Constraints adicionais:**
- Check constraint: `status IN ('closed', 'locked')`.

**Relacionamentos:**
- Nenhum relacionamento direto; a aplicação do fechamento sobre `ReportingPeriod` é feita pela API.

### 3.3 Diagrama Conceitual

```text
+-------------------+       +------------------+
| AnnualClosure     |       | ReportingPeriod  |
| (ano fechado/     |1    0,N| (mês: open/      |
|  travado)         +-------> closed/locked)   |
+-------------------+       +------------------+
                                      |
                                      | verifica (year, month)
                                      v
                              +------------------+
                              | EmissionRecord   |
                              +------------------+
```

## 4. API / Interface

### 4.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /reporting-periods` | Lista períodos. Filtros: `year`, `month`, `status`. |
| `POST /reporting-periods` | Cria um novo período. Body: `ReportingPeriodBase`. |
| `GET /reporting-periods/{id}` | Retorna um período. |
| `PUT /reporting-periods/{id}` | Atualiza dados básicos (não status). |
| `DELETE /reporting-periods/{id}` | Remove período apenas se `status = "open"`. |
| `POST /reporting-periods/{id}/close` | Fecha o período. Body opcional: `{ "closed_by": "..." }`. |
| `POST /reporting-periods/{id}/lock` | Trava o período. |
| `POST /reporting-periods/{id}/reopen` | Reabre período `"closed"`. |
| `GET /annual-closures` | Lista fechamentos anuais. Filtros: `year`, `status`. |
| `POST /annual-closures` | Cria/atualiza fechamento anual. Body: `AnnualClosureBase`. |
| `GET /annual-closures/{id}` | Retorna fechamento anual. |
| `POST /annual-closures/{id}/lock` | Trava o ano e todos os seus períodos. |

### 4.2 Schemas

- `ReportingPeriodBase`: `year`, `month`, `status` (opcional, default="open"), `opened_at`, `closed_at`, `closed_by`.
- `AnnualClosureBase`: `year`, `status` (opcional, default="closed"), `closed_at`, `locked_at`, `closed_by`.

## 5. Indicações de Testes

### 5.1 Integridade e Unicidade

- Criar `ReportingPeriod` duplicado por (`year`, `month`) → 422.
- Criar `AnnualClosure` duplicado por `year` → 422.
- `month` fora do intervalo 1–12 → 422.
- `status` inválido → 422.

### 5.2 Transições de Status

- `open → closed` permitido.
- `closed → locked` permitido.
- `closed → open` permitido.
- `locked → open` proibido → 409.
- `locked → closed` proibido → 409.

### 5.3 Bloqueio de EmissionRecord

- Criar `EmissionRecord` em mês `"open"` → sucesso.
- Criar/editar/excluir `EmissionRecord` em mês `"closed"` → 409.
- Criar/editar/excluir `EmissionRecord` em mês `"locked"` → 409.
- Criar/editar/excluir `EmissionRecord` em ano anterior a um `"locked"` → 409.

### 5.4 Fechamento Anual

- Fechar ano fecha todos os meses `"open"` daquele ano.
- Travar ano trava todos os meses daquele ano.
- Tentar travar ano com mês ainda `"open"` → 422.
- Tentar reabrir mês de ano já travado → 409.

### 5.5 Janela de Preenchimento

- Lançamento dentro da 2ª–3ª semana do mês de referência → sucesso sem alerta.
- Lançamento fora da janela em período `"open"` → sucesso com alerta/documentação.

### 5.6 Exclusão

- Excluir período `"open"` → sucesso.
- Excluir período `"closed"` → 409.
- Excluir período `"locked"` → 409.

## 6. Critérios de Aceitação

- [ ] Períodos mensais são cadastráveis com (`year`, `month`) únicos.
- [ ] Status evolui corretamente entre open, closed e locked.
- [ ] Períodos closed/locked impedem alteração em `EmissionRecord`.
- [ ] Reabertura é permitida apenas para períodos closed.
- [ ] Fechamento anual fecha/trava todos os meses do ano.
- [ ] Anos anteriores a um ano travado não podem ser reabertos.
- [ ] Lançamentos fora da janela de preenchimento geram alerta/documentação.
- [ ] Períodos fechados ou travados não podem ser excluídos.

## 7. Dependências

- SDD-000 — Introdução.
- SDD-009 — Registros de Consumo e Resultados de Emissão.

## 8. Decisões de Design

- **Granularidade mensal:** o controle mínimo é o mês, alinhado ao ciclo de coleta de `EmissionRecord`.
- **`AnnualClosure` separado:** permite representar o fechamento contábil anual sem depender exclusivamente do estado individual dos 12 meses.
- **`closed_by` como FK para `user.id`:** a autenticação existe (Entra ID — [SDD-000 §7.7/§8.1](./SDD-000-introducao.md)); a autoria do fechamento referencia o usuário.
- **`status` como string:** hoje livre ("open"/"closed"/"locked"). Recomenda-se evoluir para enum ou check constraint.
- **Bloqueio em anos anteriores:** implementado pela API consultando o maior `year` com `AnnualClosure.status = "locked"` e impedindo reabertura/edição em anos ≤ aquele ano.
- **Janela de preenchimento:** regra de negócio aplicada na API, não armazenada no banco.

## 9. Exemplos

### 9.1 Criar período de reporte

```http
POST /reporting-periods
Content-Type: application/json

{
  "year": 2025,
  "month": 3,
  "status": "open"
}
```

### 9.2 Fechar período mensal

```http
POST /reporting-periods/42/close
Content-Type: application/json

{
  "closed_by": "usuario.admin"
}
```

### 9.3 Fechar ano

```http
POST /annual-closures
Content-Type: application/json

{
  "year": 2024,
  "status": "closed",
  "closed_by": "usuario.admin"
}
```

Efeto colateral: todos os `ReportingPeriod` de 2024 com `status = "open"` passam para `"closed"`.

### 9.4 Travar ano

```http
POST /annual-closures/5/lock
```

Efeto colateral: todos os `ReportingPeriod` de 2024 passam para `"locked"` e anos anteriores não podem mais ser reabertos.

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Modelagem inicial de ReportingPeriod e AnnualClosure. |
