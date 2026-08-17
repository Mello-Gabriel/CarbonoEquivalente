# SDD-122 — RF: Períodos e Fechamento Anual

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-122 |
| Título | RF: Períodos e Fechamento Anual |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE depende de registros de consumo e resultados de emissão vinculados a meses e anos de referência. Sem controle formal de abertura, fechamento e travamento de períodos:

- Usuários podem alterar dados de meses ou anos anteriores a qualquer momento, comprometendo a auditabilidade.
- Não há delimitação de uma janela segura de preenchimento, gerando atrasos e retrabalho na validação.
- O fechamento contábil anual não é refletido no sistema, permitindo reabertura indevida de períodos já encerrados.
- Fica impossível garantir a integridade de relatórios já consolidados após aprovação gerencial.

### 1.2 Solução

Implementar um módulo funcional de controle de períodos e fechamento anual, baseado na modelagem de [SDD-017](./SDD-017-modelagem-periodos-fechamento-anual.md), que permita:

- Abrir e fechar períodos mensais individualmente.
- Executar fechamento e travamento anual.
- Bloquear edição de registros em períodos fechados ou travados, bem como em anos anteriores a um ano travado.
- Controlar a janela ideal de preenchimento, restringindo-a à 2ª e 3ª semana do mês de referência.

## 2. Comportamento Esperado

### 2.1 Funcionalidades

#### 2.1.1 Abertura de Período Mensal

- O sistema permite criar um período mensal informando `year` e `month`.
- Ao criar, o período assume `status = "open"` e registra `opened_at`.
- Não é possível criar dois períodos para o mesmo par (`year`, `month`).

#### 2.1.2 Fechamento Mensal

- O sistema permite fechar um período mensal `open`, alterando seu `status` para `"closed"`.
- Ao fechar, registram-se `closed_at` e `closed_by`.
- Períodos `closed` não permitem criação, edição nem exclusão de `EmissionRecord`.
- Um período `closed` pode ser reaberto (`status = "open"`), desde que não esteja em um ano anterior a um ano travado.

#### 2.1.3 Trava Mensal

- O sistema permite travar (`lock`) um período mensal `closed`, alterando seu `status` para `"locked"`.
- Período `locked` é definitivo: não pode ser reaberto nem ter seus dados alterados.
- Não é possível excluir períodos `closed` ou `locked`.

#### 2.1.4 Fechamento Anual

- O sistema permite executar o fechamento de um ano civil.
- Ao fechar o ano, todos os períodos mensais daquele ano ainda `open` são automaticamente fechados.
- O fechamento anual cria ou atualiza o registro de `AnnualClosure` com `status = "closed"`.

#### 2.1.5 Trava Anual

- O sistema permite travar um ano encerrado, alterando `AnnualClosure.status` para `"locked"`.
- Ao travar o ano, todos os períodos mensais daquele ano passam para `status = "locked"`.
- Anos anteriores a um ano travado não podem ser reabertos, mesmo que ainda estejam apenas `closed`.
- Não é possível travar um ano que possua algum mês ainda `open`.

#### 2.1.6 Janela de Preenchimento

- O preenchimento ideal dos dados operacionais deve ocorrer entre a 2ª e a 3ª semana do mês de referência.
- Lançamentos realizados dentro da janela em período `open` prosseguem normalmente.
- Lançamentos realizados fora da janela, mas ainda em período `open`, são permitidos, porém o sistema deve registrar um alerta/documentar o lançamento como fora do prazo.
- Lançamentos em período `closed` ou `locked` são bloqueados, independentemente da janela.

### 2.2 Fluxos Principais

#### Abertura de Período Mensal

1. Usuário acessa a tela de gestão de períodos.
2. Informa `year` e `month`.
3. Sistema valida a unicidade do par (`year`, `month`).
4. Sistema cria o período com `status = "open"` e `opened_at = now()`.
5. Sistema exibe confirmação.

#### Fechamento Mensal

1. Usuário seleciona um período `open` na lista.
2. Aciona a ação de fechamento.
3. Sistema valida que o período pode ser fechado.
4. Sistema atualiza `status = "closed"`, `closed_at = now()` e `closed_by`.
5. Sistema notifica que novos lançamentos estão bloqueados.

#### Fechamento Anual

1. Usuário seleciona um ano civil.
2. Aciona a ação de fechamento anual.
3. Sistema cria/atualiza `AnnualClosure` com `status = "closed"`.
4. Sistema fecha automaticamente todos os meses `open` do ano.
5. Sistema exibe resumo do fechamento.

#### Trava Anual

1. Usuário seleciona um ano já fechado.
2. Aciona a ação de travamento anual.
3. Sistema verifica que todos os meses do ano estão pelo menos `closed`.
4. Sistema atualiza `AnnualClosure.status = "locked"`.
5. Sistema trava todos os meses do ano.
6. Sistema bloqueia reabertura de anos anteriores.

### 2.3 Fluxos Alternativos

#### Reabertura de Período

- Usuário pode reabrir um período `closed`, retornando-o para `status = "open"`.
- A reabertura é proibida se o ano do período for igual ou anterior a um ano com `AnnualClosure.status = "locked"`.
- A reabertura é proibida para períodos `locked`.

### 2.4 Fluxos de Erro

- Tentar criar período duplicado → exibe erro 422.
- Tentar fechar período já `closed` ou `locked` → exibe erro 409.
- Tentar reabrir período `locked` → exibe erro 409.
- Tentar reabrir período de ano travado → exibe erro 409.
- Tentar travar ano com mês `open` → exibe erro 422.
- Tentar editar/excluir `EmissionRecord` em período `closed` ou `locked` → exibe erro 409.
- Tentar editar/excluir `EmissionRecord` em ano anterior a um ano travado → exibe erro 409.
- Tentar excluir período `closed` ou `locked` → exibe erro 409.

## 3. Entidades Envolvidas

O módulo de períodos e fechamento anual opera sobre as entidades modeladas em [SDD-017](./SDD-017-modelagem-periodos-fechamento-anual.md):

- **`reporting_period`**: representa o período mensal de reporte, com status (`open`, `closed`, `locked`) e auditoria de abertura/fechamento.
- **`annual_closure`**: representa o fechamento anual, controlando o travamento definitivo de um ano civil e o bloqueio de anos anteriores.

Essas entidades são manipuladas pelos endpoints e telas descritos na seção de API / Interface, sem duplicar aqui a modelagem completa das tabelas.

## 4. API / Interface

### 4.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /reporting-periods` | Lista períodos mensais. Filtros: `year`, `month`, `status`. |
| `POST /reporting-periods` | Cria um novo período mensal. Body: `ReportingPeriodCreate`. |
| `GET /reporting-periods/{id}` | Retorna detalhes de um período. |
| `PUT /reporting-periods/{id}` | Atualiza dados básicos (não status). Body: `ReportingPeriodUpdate`. |
| `DELETE /reporting-periods/{id}` | Remove período apenas se `status = "open"`. |
| `POST /reporting-periods/{id}/close` | Fecha o período mensal. Body opcional: `ReportingPeriodAction`. |
| `POST /reporting-periods/{id}/lock` | Trava o período mensal. |
| `POST /reporting-periods/{id}/reopen` | Reabre o período mensal `closed`. |
| `GET /annual-closures` | Lista fechamentos anuais. Filtros: `year`, `status`. |
| `POST /annual-closures` | Cria ou atualiza fechamento anual. Body: `AnnualClosureCreate`. |
| `GET /annual-closures/{id}` | Retorna fechamento anual. |
| `POST /annual-closures/{id}/lock` | Trava o ano e todos os seus períodos mensais. |

### 4.2 Telas

#### Tela: Gestão de Períodos

- Lista paginada de períodos mensais com filtros por ano, mês e status.
- Ações por linha: fechar, reabrir, travar (quando aplicáveis).
- Botão para abrir novo período mensal.
- Indicadores visuais de status: aberto (verde), fechado (amarelo), travado (vermelho).

#### Tela: Fechamento Anual

- Lista de anos com status de fechamento anual.
- Ação de fechar ano (fecha meses `open` restantes).
- Ação de travar ano (bloqueia definitivamente o ano e anos anteriores).
- Resumo do impacto antes da confirmação (quantos meses serão afetados).

#### Tela: Lançamento de Consumo

- Verifica automaticamente se o período do lançamento está `open`.
- Exibe alerta quando o lançamento está fora da janela de preenchimento.
- Bloqueia salvamento quando o período está `closed` ou `locked`.

### 4.3 Schemas

- `ReportingPeriodCreate`: `year`, `month`, `status` (opcional, default="open").
- `ReportingPeriodUpdate`: `opened_at`, `closed_at`, `closed_by`, `notes`.
- `ReportingPeriodAction`: `closed_by` (opcional).
- `AnnualClosureCreate`: `year`, `status` (opcional, default="closed"), `closed_by` (opcional).
- `AnnualClosureLock`: `closed_by` (opcional).

## 5. Indicações de Testes

### 5.1 Abertura de Período

- Criar período mensal válido → `status = "open"`.
- Criar período duplicado por (`year`, `month`) → 422.
- Criar período com `month` inválido → 422.

### 5.2 Fechamento e Reabertura Mensal

- Fechar período `open` → `status = "closed"`, `closed_at` preenchido.
- Fechar período já `closed` → 409.
- Reabrir período `closed` → `status = "open"`.
- Reabrir período `locked` → 409.
- Reabrir período de ano travado → 409.

### 5.3 Trava Mensal

- Travar período `closed` → `status = "locked"`.
- Travar período `open` → 422.
- Reabrir período `locked` → 409.

### 5.4 Bloqueio de Edição

- Criar/editar/excluir `EmissionRecord` em mês `open` → sucesso.
- Criar/editar/excluir `EmissionRecord` em mês `closed` → 409.
- Criar/editar/excluir `EmissionRecord` em mês `locked` → 409.
- Criar/editar/excluir `EmissionRecord` em ano anterior a um ano travado → 409.

### 5.5 Fechamento Anual

- Fechar ano fecha todos os meses `open` daquele ano.
- Fechar ano não altera meses já `closed` ou `locked`.
- Criar `AnnualClosure` duplicado por `year` → 422.

### 5.6 Trava Anual

- Travar ano trava todos os meses daquele ano.
- Tentar travar ano com mês `open` → 422.
- Após travar um ano, reabrir mês de ano anterior → 409.

### 5.7 Janela de Preenchimento

- Lançamento dentro da 2ª–3ª semana do mês de referência, período `open` → sucesso sem alerta.
- Lançamento fora da janela, período `open` → sucesso com alerta/documentação.
- Lançamento fora da janela, período `closed` → 409 (bloqueio de período prevalece).

### 5.8 Exclusão

- Excluir período `open` → sucesso.
- Excluir período `closed` → 409.
- Excluir período `locked` → 409.

## 6. Critérios de Aceitação

- [ ] Períodos mensais são abertos com (`year`, `month`) únicos.
- [ ] Períodos podem ser fechados e reabertos respeitando as regras de travamento anual.
- [ ] Períodos `closed` ou `locked` impedem criação, edição e exclusão de `EmissionRecord`.
- [ ] Fechamento anual fecha automaticamente todos os meses `open` do ano.
- [ ] Trava anual trava todos os meses do ano e impede reabertura de anos anteriores.
- [ ] Lançamentos fora da janela de preenchimento geram alerta/documentação, desde que o período esteja `open`.
- [ ] Lançamentos dentro da janela de preenchimento prosseguem sem alerta.
- [ ] Períodos `closed` ou `locked` não podem ser excluídos.
- [ ] Anos anteriores a um ano travado permanecem bloqueados para reabertura.

## 7. Dependências

- [SDD-000](./SDD-000-introducao.md) — Introdução.
- [SDD-017](./SDD-017-modelagem-periodos-fechamento-anual.md) — Modelagem de Períodos e Fechamento Anual.
- [SDD-013](./SDD-013-modelagem-tarefas-preenchimento-validacao.md) — Modelagem de Tarefas de Preenchimento e Validação (dependência indireta via `reporting_period`).
- Módulo de registros de consumo e emissão — para aplicação do bloqueio de edição.

## 8. Decisões de Design

- **Controle mensal como granularidade mínima:** alinhado ao ciclo de coleta de dados operacionais do inventário.
- **Três status para período (`open`, `closed`, `locked`):** separa o fechamento operacional mensal do bloqueio definitivo.
- **`AnnualClosure` separado:** representa o fechamento contábil/gerencial anual e controla o bloqueio de anos anteriores.
- **Bloqueio via API:** a verificação de edição em anos anteriores a um ano travado é feita pela API, não por FK.
- **Janela de preenchimento como regra de negócio:** não é armazenada no banco, mas calculada a partir da data atual e do mês de referência.
- **Alerta para lançamentos fora da janela:** mantém a flexibilidade de lançamento, mas evidencia o desvio para fins de auditoria.

## 9. Exemplos

### 9.1 Abrir período mensal

```http
POST /reporting-periods
Content-Type: application/json

{
  "year": 2026,
  "month": 6
}
```

Resposta:
```json
{
  "id": 42,
  "year": 2026,
  "month": 6,
  "status": "open",
  "opened_at": "2026-06-01T08:00:00"
}
```

### 9.2 Fechar período mensal

```http
POST /reporting-periods/42/close
Content-Type: application/json

{
  "closed_by": "usuario.gestor"
}
```

Resposta:
```json
{
  "id": 42,
  "status": "closed",
  "closed_at": "2026-07-05T10:30:00",
  "closed_by": "usuario.gestor"
}
```

### 9.3 Fechar ano

```http
POST /annual-closures
Content-Type: application/json

{
  "year": 2025,
  "status": "closed",
  "closed_by": "usuario.gestor"
}
```

Efeito colateral: todos os `ReportingPeriod` de 2025 com `status = "open"` passam para `"closed"`.

### 9.4 Travar ano

```http
POST /annual-closures/3/lock
Content-Type: application/json

{
  "closed_by": "usuario.gestor"
}
```

Efeito colateral: todos os `ReportingPeriod` de 2025 passam para `"locked"` e anos anteriores não podem mais ser reabertos.

### 9.5 Lançamento dentro da janela de preenchimento

```http
POST /emission-records
Content-Type: application/json

{
  "local_indicator_id": 10,
  "year": 2026,
  "month": 6,
  "quantity": 150.5
}
```

Considerando data atual entre a 2ª e 3ª semana de junho/2026 e período `open`: sucesso sem alerta.

### 9.6 Lançamento fora da janela de preenchimento

```http
POST /emission-records
Content-Type: application/json

{
  "local_indicator_id": 10,
  "year": 2026,
  "month": 6,
  "quantity": 150.5
}
```

Considerando data atual fora da janela de preenchimento de junho/2026 e período `open`: sucesso com alerta/documentação de lançamento fora do prazo.

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial dos requisitos funcionais de períodos e fechamento anual. |
