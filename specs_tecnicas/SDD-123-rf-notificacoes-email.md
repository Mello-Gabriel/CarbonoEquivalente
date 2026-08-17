# SDD-123 — RF: Notificações por E-mail

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-123 |
| Título | RF: Notificações por E-mail |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O sistema de inventário de GEE depende da ação pontual de preenchedores e validadores para fechar períodos de reporte. Sem uma funcionalidade de notificações por e-mail:

- Usuários não são avisados quando recebem uma nova tarefa de preenchimento ou validação.
- Não há lembretes automáticos para tarefas pendentes próximas do vencimento.
- Administradores não conseguem comunicar alertas de prazo de forma padronizada.
- Falhas temporárias de envio (indisponibilidade de servidor SMTP, timeout) resultam em perda da mensagem.
- Não há visibilidade do histórico de envios, dificultando auditoria.

### 1.2 Solução

Criar um módulo funcional de notificações por e-mail com:

- **Templates de e-mail** cadastráveis e parametrizáveis, com placeholders para dados dinâmicos.
- **Gatilhos de envio** para tarefas, lembretes e alertas de prazo.
- **Fila de envio** persistente, com rastreamento de status (`pending`, `processing`, `sent`, `failed`).
- **Mecanismo de retry** automático para falhas transitórias, com limite máximo de tentativas.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### Templates de E-mail

- Todo template possui `code` único, `name`, `notification_type`, `subject`, `body` e flag `is_active`.
- O `notification_type` indica a finalidade: `task_assignment`, `reminder`, `deadline_alert`, `validation_request`.
- `subject` e `body` podem conter placeholders no formato `{{nome_da_variavel}}`.
- Apenas templates ativos (`is_active = 1`) podem ser usados em envios automáticos.
- A edição de um template não altera mensagens já enfileiradas; apenas novos envios usam a versão atual.
- Não é possível excluir um template que possua mensagens na fila vinculadas.

#### Gatilhos de Envio

| Gatilho | Tipo | Descrição |
|---------|------|-----------|
| Atribuição de tarefa | `task_assignment` | Disparado quando uma tarefa de preenchimento ou validação é gerada para um usuário. |
| Lembrete periódico | `reminder` | Disparado periodicamente para tarefas pendentes ou em andamento. |
| Alerta de prazo | `deadline_alert` | Disparado quando a data de vencimento de uma tarefa ou período de reporte está próxima. |
| Solicitação de validação | `validation_request` | Disparado quando um preenchimento é concluído e há validador associado. |

- Cada gatilho enfileira uma mensagem para o destinatário (`recipient_id`) usando o template padrão do tipo correspondente.
- Se não houver template ativo para o tipo, o gatilho registra um aviso no log de auditoria e não enfileira a mensagem.

#### Fila de Envio

- A fila (`notification_queue`) armazena o destinatário, assunto, corpo, status, datas de agendamento/envio e mensagem de erro.
- Status possíveis: `pending`, `processing`, `sent`, `failed`.
- Uma mensagem só pode ser processada quando:
  - `status = pending`;
  - `scheduled_at` é nulo ou já foi atingido.
- Durante o envio, o status muda temporariamente para `processing` para evitar concorrência entre workers.
- Ao concluir com sucesso, `status` muda para `sent` e `sent_at` é preenchido.
- Em caso de falha, `status` retorna para `failed`, `error_message` registra o motivo e `retry_count` é incrementado.
- Mensagens com `status = sent` não podem ser editadas nem reprocessadas manualmente.

#### Retry em Falhas

- O sistema tenta reenviar mensagens `failed` até um número máximo de tentativas (ex.: 3).
- Entre as tentativas, aplica-se um atraso crescente (*exponential backoff*): 5 min, 15 min, 45 min.
- O campo `next_retry_at` indica quando a mensagem estará novamente elegível para envio.
- Após atingir o limite de tentativas, a mensagem permanece em `failed` e pode ser reprocessada manualmente por um administrador.

#### Envio Ad-hoc

- Administradores podem criar mensagens na fila manualmente, com ou sem template.
- Quando `template_id` é informado, `subject` e `body` podem ser omitidos e serão copiados do template.
- O remetente pode optar por agendar o envio informando `scheduled_at`.

### 2.2 Fluxo de Envio Automático

1. Gatilho de negócio detecta a necessidade de notificação (ex.: tarefa criada).
2. Sistema localiza o template ativo do tipo correspondente.
3. Sistema substitui os placeholders pelos valores do contexto.
4. Sistema cria registro na fila com `status = pending`.
5. Worker de envio consome a fila periodicamente.
6. Para cada mensagem elegível:
   1. Atualiza `status` para `processing`.
   2. Renderiza o corpo final (HTML/texto) a partir do template/valores.
   3. Envia via servidor SMTP configurado.
   4. Em caso de sucesso, atualiza para `sent` e preenche `sent_at`.
   5. Em caso de falha, incrementa `retry_count`, registra erro e agenda `next_retry_at` (se dentro do limite).

### 2.3 Fluxos Alternativos e de Erro

- **Template inativo:** o envio automático é abortado e o evento é registrado em log.
- **Destinatário sem e-mail:** a mensagem vai para `failed` com erro descritivo.
- **Falha de SMTP:** a mensagem é marcada como `failed` e entra no fluxo de retry.
- **Limite de retry atingido:** mensagem permanece em `failed`; administrador pode visualizar e reprocessar manualmente.
- **Reprocessamento manual:** `POST /notification-queue/{id}/retry` redefine `status = pending`, limpa `error_message` e incrementa uma nova tentativa.

## 3. API / Interface

### 3.1 Endpoints

#### Templates de E-mail

| Endpoint | Descrição |
|----------|-----------|
| `GET /notification-templates` | Lista templates. Filtros: `notification_type`, `is_active`, `code`. |
| `POST /notification-templates` | Cria um template. |
| `GET /notification-templates/{id}` | Retorna um template. |
| `PUT /notification-templates/{id}` | Atualiza um template. |
| `DELETE /notification-templates/{id}` | Remove o template se não houver mensagens na fila. |

#### Fila de Envio

| Endpoint | Descrição |
|----------|-----------|
| `GET /notification-queue` | Lista mensagens da fila. Filtros: `recipient_id`, `template_id`, `status`, `scheduled_at`, `created_at`. |
| `POST /notification-queue` | Cria uma mensagem na fila (ad-hoc ou a partir de template). |
| `GET /notification-queue/{id}` | Retorna uma mensagem da fila. |
| `PUT /notification-queue/{id}` | Atualiza uma mensagem `pending` (não permite alterar status). |
| `DELETE /notification-queue/{id}` | Remove uma mensagem `pending` ou `failed` da fila. |
| `POST /notification-queue/{id}/send` | Processa o envio imediato de uma mensagem `pending`. |
| `POST /notification-queue/{id}/retry` | Reprocessa uma mensagem `failed` ou com retry esgotado. |
| `POST /notification-queue/process-pending` | Processa em lote todas as mensagens `pending` dentro do horário agendado. |

#### Gatilhos de Negócio

| Endpoint | Descrição |
|----------|-----------|
| `POST /tasks/{id}/notify` | Enfileira notificação de atribuição da tarefa para o responsável. |
| `POST /reporting-periods/{id}/notify-pending` | Enfileira lembretes para tarefas pendentes do período. |
| `POST /reporting-periods/{id}/notify-deadline` | Enfileira alertas de prazo para tarefas próximas do vencimento. |

### 3.2 Schemas

- `NotificationTemplateBase`: `code`, `name`, `notification_type`, `subject`, `body`, `is_active`.
- `NotificationQueueBase`: `recipient_id`, `template_id` (opcional), `subject`, `body`, `scheduled_at`.
- `NotificationQueueCreate`: `recipient_id`, `template_id` (opcional), `context` (opcional, mapa de placeholders), `subject` (opcional), `body` (opcional), `scheduled_at` (opcional).
- `NotificationQueueResponse`: idem base + `id`, `status`, `sent_at`, `error_message`, `retry_count`, `next_retry_at`, `created_at`, `updated_at`.
- `NotificationSendResponse`: `id`, `status`, `sent_at`, `error_message`.

### 3.3 Telas

- **Administração de Templates:** lista, criação, edição e exclusão de templates com preview de placeholders.
- **Monitoramento da Fila:** dashboard com filtros por status, destinatário, tipo e período; permite reprocessamento manual.
- **Configurações de E-mail:** servidor SMTP, remetente padrão, horários de lembretes, limite de retries e intervalos.

## 4. Indicações de Testes

### 4.1 Templates

- Criar template com `code` duplicado → 422.
- Criar template com `notification_type` inválido → 422.
- Editar template ativo → versão antiga permanece inalterada nas mensagens já enfileiradas.
- Excluir template com mensagens na fila → 409.

### 4.2 Fila de Envio

- Criar mensagem a partir de template ativo → `subject`/`body` copiados e placeholders substituídos.
- Criar mensagem ad-hoc sem `subject`/`body` → 422.
- Processar mensagem `pending` → status muda para `sent` e `sent_at` preenchido.
- Processar mensagem com `scheduled_at` futuro → não é enviada pelo job de lote.
- Processar mensagem com falha simulada de SMTP → status `failed`, `retry_count = 1`, `next_retry_at` calculado.
- Reprocessar mensagem `failed` antes do limite → status retorna para `pending` e `error_message` limpo.
- Reprocessar mensagem `sent` → 409.
- Editar mensagem `sent` → 409.

### 4.3 Retry

- Falha em 1ª tentativa → agendado para retry em 5 min.
- Falha em 2ª tentativa → agendado para retry em 15 min.
- Falha em 3ª tentativa → permanece `failed`; reprocessamento manual ainda é permitido.
- Sucesso em retry → status `sent` e `retry_count` mantido para auditoria.

### 4.4 Gatilhos de Negócio

- Gerar tarefas para um período → notificações `task_assignment` enfileiradas para os responsáveis.
- Concluir preenchimento com validador associado → notificação `validation_request` enfileirada.
- Acionar lembrete periódico → apenas tarefas `pending`/`in_progress` recebem `reminder`.
- Acionar alerta de prazo → apenas tarefas com prazo dentro do intervalo configurado recebem `deadline_alert`.

### 4.5 Edge Cases

- Template do tipo requisitado está inativo → log de auditoria gerado, nenhuma mensagem enfileirada.
- Destinatário sem e-mail cadastrado → mensagem vai para `failed` com mensagem descritiva.
- Servidor SMTP indisponível por tempo superior ao limite de retry → mensagens acumulam em `failed`.
- Concorrência entre workers → apenas um worker processa cada mensagem devido ao status `processing`.

## 5. Critérios de Aceitação

- [ ] Templates de e-mail são cadastráveis com código único e tipo fixo.
- [ ] Templates suportam placeholders que são substituídos no momento do envio.
- [ ] Tarefas geradas automaticamente disparam notificação `task_assignment` para o responsável.
- [ ] Lembretes periódicos são enviados para tarefas pendentes.
- [ ] Alertas de prazo são enviados antes do vencimento configurado.
- [ ] Conclusão de preenchimento dispara `validation_request` para o validador associado.
- [ ] Fila de envio registra status `pending`, `processing`, `sent` e `failed`.
- [ ] Falhas de envio acionam retry automático com backoff exponencial até o limite configurado.
- [ ] Administradores podem reprocessar mensagens `failed` manualmente.
- [ ] Mensagens enviadas (`sent`) não podem ser editadas.
- [ ] Envios são auditáveis (quem/ quando/ template/ destinatário/ status).

## 6. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md)
- [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-013 — Modelagem de Tarefas de Preenchimento e Validação](./SDD-013-modelagem-tarefas-preenchimento-validacao.md)
- [SDD-017 — Modelagem de Períodos de Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md)
- [SDD-018 — Modelagem de Notificações e E-mail](./SDD-018-modelagem-notificacoes-email.md)
- [SDD-015 — Modelagem de Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Fila persistente:** mensagens ficam armazenadas no banco, garantindo rastreabilidade e tolerância a falhas temporárias.
- **Separação template/fila:** permite reuso de templates padronizados e ainda suporta envios ad-hoc sem template.
- **Status `processing`:** introduzido além dos status da modelagem para prevenir envios duplicados em cenários concorrentes.
- **Retry com backoff exponencial:** minimiza impacto de falhas transitórias sem sobrecarregar o servidor de e-mail.
- **Campos `retry_count` e `next_retry_at`:** extensão necessária à modelagem base para controle de retry.
- **Placeholder simples (`{{variavel}}`):** formato legível e fácil de substituir no backend e no preview da interface.
- **Gatilhos disparados por endpoints/regras de negócio:** o envio não é automático no momento da criação da tarefa, mas acionado por chamadas explícitas, mantendo controle operacional.

## 8. Exemplos

### 8.1 Template de atribuição de tarefa

```http
POST /notification-templates
Content-Type: application/json

{
  "code": "task-assignment",
  "name": "Atribuição de Tarefa",
  "notification_type": "task_assignment",
  "subject": "Nova tarefa: {{task_name}}",
  "body": "Olá {{user_name}},\n\nVocê foi designado para a tarefa '{{task_name}}' do período {{period}}.\nAcesse o sistema para mais detalhes.",
  "is_active": 1
}
```

### 8.2 Enfileirar notificação via gatilho de tarefa

```http
POST /tasks/101/notify
```

Resposta:

```json
{
  "id": 55,
  "recipient_id": 7,
  "template_id": 2,
  "subject": "Nova tarefa: Lançamento de Combustível - Jan/2026",
  "body": "Olá João,\n\nVocê foi designado para a tarefa 'Lançamento de Combustível - Jan/2026' do período 01/2026.\nAcesse o sistema para mais detalhes.",
  "status": "pending",
  "scheduled_at": null,
  "retry_count": 0,
  "next_retry_at": null
}
```

### 8.3 Processar envios pendentes em lote

```http
POST /notification-queue/process-pending
```

Resposta:

```json
{
  "processed": 12,
  "sent": 10,
  "failed": 2
}
```

### 8.4 Reprocessar mensagem após falha

```http
POST /notification-queue/55/retry
```

Resposta:

```json
{
  "id": 55,
  "status": "pending",
  "retry_count": 1,
  "next_retry_at": null
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação funcional inicial de notificações por e-mail, templates, fila e retry. |
