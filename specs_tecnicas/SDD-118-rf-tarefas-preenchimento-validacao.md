# SDD-118 — RF: Tarefas de Preenchimento e Validação

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-118 |
| Título | RF: Tarefas de Preenchimento e Validação |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE depende de dados operacionais mensais lançados por múltiplas áreas e unidades de negócio. Sem um fluxo formal de tarefas:

- Fica difícil saber quais indicadores ainda estão pendentes de preenchimento em um período.
- Não há separação clara entre quem lança os dados e quem os revisa, aumentando o risco de erros não detectados.
- Ações de preenchimento, envio para validação, aprovação e reprovação ocorrem de forma descentralizada, sem rastro de estado.
- Coordenadores e validadores não têm visão consolidada do progresso do fechamento mensal.

### 1.2 Solução

Criar um módulo funcional de tarefas de preenchimento e validação que:

- Gere automaticamente tarefas para cada período de reporte a partir das associações usuário-indicador (`user_local_indicator`).
- Ofereça um dashboard com visão por status, responsável, período e unidade de negócio.
- Suporte as ações: preencher, enviar para validação, validar e reprovar com comentário.
- Garanta que quem preenche não valide a mesma instância de indicador no mesmo período.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### Geração Automática de Tarefas

- A geração é acionada automaticamente quando um período de reporte é criado ou manualmente pelo endpoint `POST /reporting-periods/{id}/generate-tasks`.
- Para cada associação `user_local_indicator` ativa (`is_active = 1`) vinculada a um `LocalIndicator` ativo:
  - Se `can_fill = 1`, cria-se uma tarefa do tipo `"fill"`.
  - Se `can_validate = 1`, cria-se uma tarefa do tipo `"validate"`.
- Tarefas já existentes para a mesma associação/período/tipo não são recriadas nem sobrescritas.
- A geração retorna a quantidade de tarefas criadas por tipo.

#### Tipos e Status das Tarefas

- Tarefa `"fill"`: representa a responsabilidade de lançar os registros de consumo de um indicador no período.
- Tarefa `"validate"`: representa a responsabilidade de revisar e aprovar os dados lançados.
- Status possíveis:
  - `"pending"`: aguardando início.
  - `"in_progress"`: em andamento.
  - `"filled"`: preenchimento concluído e enviado para validação.
  - `"validated"`: validação aprovada.
  - `"rejected"`: validação reprovada com comentário.
  - `"cancelled"`: tarefa cancelada por motivo operacional.

#### Separação de Responsabilidades

- Um usuário que possui permissão de preenchimento (`can_fill = 1`) e de validação (`can_validate = 1`) na mesma associação `user_local_indicator` recebe duas tarefas distintas para o mesmo indicador/período.
- A regra "quem preenche não valida" é aplicada no momento da ação: o sistema não permite que o mesmo usuário execute a ação de validação (`POST /tasks/{id}/validate`) de uma tarefa `"validate"` cujo par de preenchimento (`"fill"`) tenha sido concluído pelo próprio usuário.
- Para fins de auditoria, o identificador do usuário que executou cada ação é registrado em log (conforme [SDD-015](./SDD-015-modelagem-logs-auditoria.md)).

#### Transições de Status Permitidas

| De / Para | `pending` | `in_progress` | `filled` | `validated` | `rejected` | `cancelled` |
|-----------|-----------|---------------|----------|-------------|------------|-------------|
| `pending` | — | Sim | Sim¹ | Não | Não | Sim |
| `in_progress` | Sim | — | Sim | Não | Não | Sim |
| `filled` | Sim² | Não | — | Sim | Sim | Sim |
| `validated` | Não | Não | Não | — | Não | Não |
| `rejected` | Não | Sim³ | Não | Não | — | Sim |
| `cancelled` | Sim | Não | Não | Não | Não | — |

- ¹ Preenchimento direto sem passar por `in_progress`.
- ² Retorno à fila de preenchimento após rejeição.
- ³ Recomeço do trabalho de preenchimento após rejeição.
- `validated` é terminal: não pode ser alterado.
- `cancelled` pode ser reaberto para `pending`.

#### Ações do Usuário

**Preencher (`POST /tasks/{id}/fill`)**

1. Verifica se a tarefa é do tipo `"fill"`.
2. Verifica se o usuário autenticado é o responsável pela tarefa (via `user_local_indicator.user_id`).
3. Permite que o usuário lance ou edite `EmissionRecord` vinculados ao `LocalIndicator` e ao `reporting_period` da tarefa.
4. Ao concluir, a tarefa passa para `"filled"` e é criada/atualizada a correspondente tarefa `"validate"` para o mesmo `LocalIndicator`/`reporting_period`, se existir.

**Enviar para Validação (`POST /tasks/{id}/submit-for-validation`)**

1. Disponível apenas para tarefas `"fill"`.
2. Verifica se há pelo menos um `EmissionRecord` associado ao indicador no período.
3. Transiciona a tarefa `"fill"` para `"filled"`.
4. Se a tarefa `"validate"` correspondente estiver `"pending"`, passa para `"in_progress"`.

**Validar (`POST /tasks/{id}/validate`)**

1. Disponível apenas para tarefas `"validate"`.
2. Verifica se o usuário autenticado é o responsável pela tarefa `"validate"`.
3. Verifica se a tarefa `"fill"` correspondente está em `"filled"`.
4. Aplica a regra "quem preenche não valida": se o usuário que concluiu o preenchimento for o mesmo que está tentando validar, retorna 403.
5. Transiciona a tarefa `"validate"` para `"validated"`.
6. Registra data/hora e usuário da validação.

**Reprovar (`POST /tasks/{id}/reject`)**

1. Disponível apenas para tarefas `"validate"`.
2. Verifica se o usuário autenticado é o responsável pela tarefa `"validate"`.
3. Exige um comentário (`comment`) com no mínimo 10 caracteres.
4. Aplica a regra "quem preenche não valida".
5. Transiciona a tarefa `"validate"` para `"rejected"`.
6. Transiciona a tarefa `"fill"` correspondente para `"pending"` ou `"in_progress"`, conforme escolha do validador.
7. O comentário fica registrado no histórico da tarefa.

### 2.2 Fluxos Principais

#### Fluxo 1 — Preenchimento e Aprovação

1. O período de reporte é criado e as tarefas são geradas automaticamente.
2. O preenchedor acessa o dashboard, filtra suas tarefas pendentes e inicia o preenchimento.
3. O preenchedor lança os `EmissionRecord` necessários.
4. O preenchedor envia a tarefa para validação.
5. O validador acessa o dashboard, visualiza a tarefa em validação e aprova.
6. O sistema registra a validação e considera o indicador concluído para aquele período.

#### Fluxo 2 — Preenchimento Reprovado

1. O validador acessa a tarefa de validação.
2. Identifica inconsistências nos dados lançados.
3. Informa um comentário e reprova a tarefa.
4. A tarefa de preenchimento retorna para o responsável.
5. O preenchedor corrige os dados e reenvia para validação.
6. O validador aprova.

#### Fluxo 3 — Regeneração de Tarefas

1. Um novo usuário é associado a um `LocalIndicator` já existente com permissão de preenchimento.
2. O coordenador aciona `POST /reporting-periods/{id}/generate-tasks` para um período em aberto.
3. O sistema cria apenas a tarefa faltante, sem afetar as demais.

### 2.3 Fluxos de Erro

- Usuário tenta preencher uma tarefa `"validate"` → 422.
- Usuário tenta validar uma tarefa `"fill"` → 422.
- Usuário tenta validar uma tarefa cuja tarefa de preenchimento ainda não foi enviada → 409.
- Usuário tenta validar uma tarefa que ele mesmo preencheu → 403.
- Usuário tenta rejeitar sem informar comentário → 422.
- Usuário tenta reabrir uma tarefa `"validated"` → 409.
- Tarefa em período `"locked"` ou `"closed"` é alterada → 409.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /tasks` | Lista tarefas. Filtros: `user_id`, `local_indicator_id`, `business_unit_id`, `reporting_period_id`, `type`, `status`, `assigned_to_me`. |
| `GET /tasks/{id}` | Retorna detalhes da tarefa, incluindo histórico de ações. |
| `POST /tasks/{id}/start` | Transiciona tarefa para `"in_progress"`. |
| `POST /tasks/{id}/fill` | Ação de preenchimento: abre tela de lançamento de `EmissionRecord`. |
| `POST /tasks/{id}/submit-for-validation` | Envia tarefa `"fill"` para validação. |
| `POST /tasks/{id}/validate` | Aprova tarefa `"validate"`. |
| `POST /tasks/{id}/reject` | Reprova tarefa `"validate"` com comentário. |
| `POST /tasks/{id}/cancel` | Cancela tarefa. |
| `POST /tasks/{id}/reopen` | Reabre tarefa `"cancelled"` para `"pending"`. |
| `GET /tasks/dashboard` | Retorna resumo para o dashboard: contadores por status, por período e por responsável. |
| `GET /tasks/{id}/history` | Retorna histórico de transições e comentários da tarefa. |

### 3.2 Schemas

- `TaskListFilter`: `user_id`, `local_indicator_id`, `business_unit_id`, `reporting_period_id`, `type`, `status`, `assigned_to_me`.
- `TaskDetailResponse`: `id`, `type`, `status`, `reporting_period`, `local_indicator`, `business_unit`, `assigned_user`, `created_at`, `updated_at`, `completed_at`, `notes`, `can_fill`, `can_validate`.
- `TaskSubmitForValidationRequest`: `notes` (opcional).
- `TaskValidateRequest`: `notes` (opcional).
- `TaskRejectRequest`: `comment` (obrigatório, mínimo 10 caracteres), `return_status` (`"pending"` ou `"in_progress"`, default `"pending"`).
- `TaskDashboardResponse`: `total`, `pending`, `in_progress`, `filled`, `validated`, `rejected`, `cancelled`, `by_period`, `by_user`.
- `TaskHistoryEntry`: `id`, `action`, `from_status`, `to_status`, `comment`, `performed_by`, `performed_at`.

### 3.3 Telas

#### Dashboard de Tarefas

- Visão centralizada com cards de contagem por status.
- Tabela/lista de tarefas com colunas: período, indicador, unidade de negócio, responsável, tipo, status, data de atualização.
- Filtros laterais: período, unidade de negócio, responsável, tipo, status.
- Ações rápidas por linha conforme permissão do usuário logado e tipo/status da tarefa.
- Botão "Gerar Tarefas" visível para perfis administrativos quando o período estiver aberto.

#### Tela de Preenchimento da Tarefa

- Cabeçalho com informações do indicador, período e BU.
- Lista de `EmissionRecord` já lançados para o indicador no período.
- Botão "Lançar Consumo" redirecionando para o formulário de emissão.
- Botão "Enviar para Validação" habilitado apenas quando houver ao menos um registro.

#### Tela de Validação da Tarefa

- Cabeçalho com informações do indicador, período, BU e preenchedor responsável.
- Resumo dos registros lançados e resultados calculados.
- Botão "Validar".
- Botão "Reprovar" que exibe campo de comentário obrigatório.

## 4. Indicações de Testes

### 4.1 Geração Automática

- Criar período de reporte gera tarefas para todas as associações `user_local_indicator` ativas.
- Associação com `can_fill = 1` gera tarefa `"fill"`.
- Associação com `can_validate = 1` gera tarefa `"validate"`.
- Associação com ambas gera duas tarefas.
- Regenerar não cria duplicatas.
- Inativar `user_local_indicator` não remove tarefas já criadas, mas impede novas gerações.

### 4.2 Transições de Status

- `pending → in_progress → filled → validated` permitido.
- `filled → rejected → pending → filled → validated` permitido.
- `validated → qualquer outro` bloqueado.
- `cancelled → pending` permitido.

### 4.3 Ações e Permissões

- Usuário sem vínculo à tarefa tenta executar ação → 403.
- Usuário tenta validar tarefa que ele preencheu → 403.
- Usuário tenta rejeitar sem comentário → 422.
- Comentário com menos de 10 caracteres → 422.
- Usuário tenta validar antes do preenchimento ser enviado → 409.

### 4.4 Dashboard

- Contadores refletem corretamente os filtros aplicados.
- Usuário com perfil `admin_geral` visualiza tarefas de todas as BUs.
- Usuário com perfil operacional visualiza apenas tarefas atribuídas a si ou às suas BUs.

### 4.5 Integração com Períodos

- Tarefa em período `"locked"` não pode ser alterada → 409.
- Tarefa em período `"closed"` não pode ser alterada → 409.
- Tarefas de períodos abertos permitem todas as transições válidas.

## 5. Critérios de Aceitação

- [ ] Tarefas são geradas automaticamente na criação de um período de reporte.
- [ ] Regeneração de tarefas cria apenas as tarefas faltantes.
- [ ] Dashboard exibe contadores por status e permite filtrar por período, BU, responsável e tipo.
- [ ] Preenchedor consegue lançar registros de consumo a partir da tarefa e enviá-la para validação.
- [ ] Validador consegue aprovar ou reprovar com comentário obrigatório.
- [ ] O mesmo usuário não consegue validar uma tarefa que ele mesmo preencheu.
- [ ] Tarefas validadas são consideradas concluídas e não podem ser reabertas.
- [ ] Reprovação retorna a tarefa de preenchimento ao responsável com status adequado.
- [ ] Ações em períodos fechados ou travados são bloqueadas.

## 6. Dependências

- [SDD-013 — Modelagem de Tarefas de Preenchimento e Validação](./SDD-013-modelagem-tarefas-preenchimento-validacao.md)
- [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-017 — Modelagem de Períodos e Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md)
- [SDD-015 — Modelagem de Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Geração automática vinculada à criação do período:** simplifica o operacional e reduz risco de esquecimento, mantendo a regeneração manual como alternativa.
- **Dois tipos de tarefa independentes:** `fill` e `validate` coexistem, permitindo auditoria separada de cada etapa.
- **Regra "quem preenche não valida" verificada na ação:** em vez de impedir a associação dupla no cadastro, o sistema bloqueia apenas a execução da validação pelo mesmo usuário, dando flexibilidade organizacional.
- **Status `filled` intermediário:** distingue tarefas que foram concluídas do ponto de vista operacional mas ainda não validadas.
- **Status `rejected` com retorno controlado:** o validador decide se a tarefa de preenchimento volta para `pending` ou `in_progress`.
- **Comentário obrigatório na reprovação:** garante rastreabilidade do motivo da devolução.
- **Dashboard com abstração por BU:** facilita o acompanhamento por gestores operacionais sem expor dados de outras unidades.

## 8. Exemplos

### 8.1 Listar tarefas do usuário logado

```http
GET /tasks?assigned_to_me=true&status=pending
```

### 8.2 Enviar tarefa de preenchimento para validação

```http
POST /tasks/123/submit-for-validation
Content-Type: application/json

{
  "notes": "Consumos de janeiro lançados e calculados."
}
```

### 8.3 Reprovar tarefa de validação

```http
POST /tasks/124/reject
Content-Type: application/json

{
  "comment": "Fator de emissão aplicado incorretamente na linha 3; favor corrigir.",
  "return_status": "in_progress"
}
```

### 8.4 Validar tarefa

```http
POST /tasks/124/validate
Content-Type: application/json

{
  "notes": "Dados conferidos com a planilha de controle."
}
```

### 8.5 Resumo do dashboard

```json
{
  "total": 120,
  "pending": 45,
  "in_progress": 30,
  "filled": 25,
  "validated": 15,
  "rejected": 4,
  "cancelled": 1,
  "by_period": [
    { "period": "2026-01", "pending": 20, "validated": 10 }
  ],
  "by_user": [
    { "user_id": 5, "name": "Ana Souza", "in_progress": 12 }
  ]
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do módulo funcional de tarefas de preenchimento e validação. |
