# SDD-018 — Modelagem de Notificações e E-mail

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-018 |
| Título | Modelagem de Notificações e E-mail |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O sistema de inventário de GEE precisa comunicar eventos operacionais e administrativos aos usuários (atribuição de tarefas, lembretes, alertas de prazo, solicitações de validação). Sem uma estrutura dedicada:

- Não há rastreabilidade de quais mensagens foram enviadas, agendadas ou falharam.
- O conteúdo de e-mails é replicado em vários pontos do código, dificultando manutenção e padronização.
- Não é possível diferenciar o tipo da notificação nem adiar o envio para horários específicos.

### 1.2 Solução

Criar duas entidades:

- **`notification_template`**: modelos reutilizáveis de mensagem, com tipo fixo, assunto e corpo.
- **`notification_queue`**: fila de envio, vinculada a um destinatário e, opcionalmente, a um template, com status de processamento e datas de agendamento/envio.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### NotificationTemplate

- O `code` é único global.
- `name` é obrigatório e descritivo.
- `notification_type` é obrigatório e deve ser um dos valores: `task_assignment`, `reminder`, `deadline_alert`, `validation_request`.
- `subject` e `body` são obrigatórios e podem conter placeholders (ex.: `{{user_name}}`, `{{deadline_date}}`) a serem substituídos no momento do envio.
- `is_active` indica se o template pode ser usado para novos envios.
- Não é possível excluir um template que possua mensagens na fila (`NotificationQueue`) vinculadas.

#### NotificationQueue

- Pertence obrigatoriamente a um destinatário (`recipient_id`).
- `template_id` é opcional. Quando preenchido, o `subject` e `body` da fila são preenchidos a partir do template, mas podem ser sobrescritos.
- Quando `template_id` é nulo, o envio é ad-hoc e `subject`/`body` são obrigatórios.
- `status` é obrigatório, com valores: `pending`, `processing`, `sent`, `failed` (ver [SDD-000 §13](./SDD-000-introducao.md); `processing` evita envios duplicados em concorrência).
- `scheduled_at` é opcional. Quando nulo, a mensagem fica disponível para envio imediato.
- `sent_at` é preenchido automaticamente quando o status muda para `sent`.
- `error_message` é preenchido quando o status muda para `failed`.
- `created_at` e `updated_at` são preenchidos automaticamente pelo servidor.
- Não é possível editar uma mensagem já enviada (`status = sent`).

### 2.2 Fluxo de Envio

1. Uma mensagem é criada na fila com `status = pending`.
2. Se `scheduled_at` for informado, o enviador só a processa após esse horário.
3. No envio, placeholders do template (se houver) são substituídos pelos dados do contexto.
4. Em caso de sucesso, `status` muda para `sent` e `sent_at` é atualizado.
5. Em caso de falha, `status` muda para `failed` e `error_message` registra o motivo.

### 2.3 Integrações

- `NotificationQueue` referencia `NotificationTemplate` (opcional) e o destinatário (`recipient_id`).
- Tipos como `task_assignment`, `deadline_alert` e `validation_request` serão disparados por regras de negócio futuras de workflow e aprovação.

## 3. Modelagem de Dados

### 3.1 Tabela `notification_template`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `code` | `String` | Sim | `UNIQUE`, não nulo | Código único do template. |
| `name` | `String` | Sim | não nulo | Nome descritivo. |
| `notification_type` | `String` | Sim | não nulo | Tipo: `task_assignment`, `reminder`, `deadline_alert`, `validation_request`. |
| `subject` | `String` | Sim | não nulo | Assunto do e-mail. |
| `body` | `Text` | Sim | não nulo | Corpo da mensagem. |
| `is_active` | `Integer` | Não | default=1 | Flag de ativo. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Data de criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Data de atualização. |

**Constraints adicionais:**
- `UniqueConstraint("code")`.

**Relacionamentos:**
- `notification_queues` → `NotificationQueue` (1:N, `RESTRICT`).

### 3.2 Tabela `notification_queue`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `recipient_id` | `Integer` | Sim | FK → `user.id`, `RESTRICT` | Destinatário da notificação. |
| `template_id` | `Integer` | Não | FK → `notification_template.id`, `RESTRICT` | Template de origem (opcional). |
| `subject` | `String` | Sim | não nulo | Assunto efetivo do e-mail. |
| `body` | `Text` | Sim | não nulo | Corpo efetivo da mensagem. |
| `status` | `String` | Sim | default="pending" | Status: `pending`, `processing`, `sent`, `failed`. |
| `sent_at` | `DateTime` | Não | nullable | Data/hora do envio. |
| `scheduled_at` | `DateTime` | Não | nullable | Data/hora agendada para envio. |
| `error_message` | `String` | Não | nullable | Motivo da falha. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Data de criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Data de atualização. |

**Constraints adicionais:**
- Check implícito em `status` (`pending`, `sent`, `failed`).
- `sent_at` deve ser nulo enquanto `status != sent`.

**Relacionamentos:**
- `template` → `NotificationTemplate` (N:1).
- `recipient` → `User` (N:1).

### 3.3 Diagrama Conceitual

```text
+-------------------------+       +---------------------+
| NotificationTemplate    |<----->| NotificationQueue   |
|                         |  1:N  |                     |
+-------------------------+       +---------------------+
                                          |
                                          v
                                        User
```

## 4. API / Interface

- Endpoints CRUD: `/notification-templates`, `/notification-queue`.
- `GET /notification-templates` aceita filtros por `notification_type`, `is_active`, `code`.
- `GET /notification-queue` aceita filtros por `recipient_id`, `template_id`, `status`, `scheduled_at`.

### 4.1 Endpoints de Processamento

| Endpoint | Descrição |
|----------|-----------|
| `POST /notification-queue` | Cria uma nova mensagem na fila. Body: `NotificationQueueBase`. |
| `POST /notification-queue/{id}/send` | Processa o envio imediato de uma mensagem `pending`. Atualiza `status` e `sent_at`. |
| `POST /notification-queue/{id}/retry` | Reprocessa uma mensagem `failed`, retornando para `pending`. |
| `POST /notification-queue/process-pending` | Processa em lote todas as mensagens `pending` cujo `scheduled_at` seja nulo ou já tenha passado. |

### 4.2 Schemas

- `NotificationTemplateBase`: `code`, `name`, `notification_type`, `subject`, `body`, `is_active`.
- `NotificationQueueBase`: `recipient_id`, `template_id` (opcional), `subject`, `body`, `scheduled_at`.
- Quando `template_id` é informado, `subject` e `body` podem ser omitidos e serão copiados do template.

## 5. Indicações de Testes

### 5.1 Integridade Referencial

- Excluir `notification_template` com mensagens na fila vinculadas → 409.
- Excluir `user` com mensagens na fila vinculadas → 409.

### 5.2 Unicidade

- Template com `code` duplicado → erro.

### 5.3 Fluxo de Envio

- Criar mensagem a partir de template → `subject` e `body` copiados corretamente.
- Criar mensagem ad-hoc (sem template) → `subject` e `body` obrigatórios.
- Processar envio `pending` → status muda para `sent` e `sent_at` é preenchido.
- Processar envio `pending` com falha simulada → status muda para `failed` e `error_message` é preenchido.
- Reprocessar mensagem `failed` → status retorna para `pending`.
- Editar mensagem `sent` → 422 ou 409.

### 5.4 Agendamento

- Mensagem `pending` com `scheduled_at` futuro não é processada pelo job de lote.
- Mensagem `pending` com `scheduled_at` passado é processada normalmente.
- Mensagem `pending` sem `scheduled_at` é processada imediatamente.

### 5.5 Tipos de Notificação

- Criar templates para cada `notification_type` (`task_assignment`, `reminder`, `deadline_alert`, `validation_request`).
- Rejeitar `notification_type` inválido → 422.
- Rejeitar `status` inválido → 422.

## 6. Critérios de Aceitação

- [ ] Templates de notificação são cadastráveis com código único e tipo fixo.
- [ ] Mensagens podem ser enfileiradas a partir de um template ou de forma ad-hoc.
- [ ] Cada mensagem mantém status `pending`, `sent` ou `failed`.
- [ ] Envio preenche `sent_at`; falha preenche `error_message`.
- [ ] Mensagens podem ser agendadas para envio futuro.
- [ ] Job de lote processa apenas mensagens pendentes dentro do horário agendado.
- [ ] Templates e usuários não podem ser excluídos enquanto houver mensagens vinculadas.

## 7. Dependências

- SDD-000 — Introdução.
- Modelagem de usuários (`user`) — dependência futura; `recipient_id` deve referenciar a tabela de usuários quando existir.

## 8. Decisões de Design

- **Separação template/fila:** permite reuso de mensagens padronizadas e ainda suporta envios pontuais sem template.
- **`template_id` opcional na fila:** flexibiliza notificações ad-hoc (alertas gerados por regras customizadas).
- **`status` como string:** hoje os valores são strings (`pending`, `sent`, `failed`). Recomenda-se evoluir para enum ou check constraint.
- **`notification_type` como string:** os tipos são fixos, mas armazenados como string para simplicidade. Recomenda-se enum no futuro.
- **Agendamento via `scheduled_at`:** o envio só ocorre quando o campo é nulo ou já passou, permitindo lembretes e alertas programados.
- **Placeholder no corpo/assunto:** a substituição é responsabilidade do processador de envio, não do modelo de dados.

## 9. Exemplos

### 9.1 Template de alerta de prazo

```http
POST /notification-templates
Content-Type: application/json

{
  "code": "deadline-alert",
  "name": "Alerta de Prazo de Lançamento",
  "notification_type": "deadline_alert",
  "subject": "Prazo próximo: {{task_name}}",
  "body": "Olá {{user_name}},\n\nA tarefa {{task_name}} vence em {{deadline_date}}.",
  "is_active": 1
}
```

### 9.2 Enfileirar notificação a partir de template

```http
POST /notification-queue
Content-Type: application/json

{
  "recipient_id": 5,
  "template_id": 3,
  "scheduled_at": "2026-06-20T09:00:00"
}
```

Resposta:
```json
{
  "id": 42,
  "recipient_id": 5,
  "template_id": 3,
  "subject": "Prazo próximo: Lançamento Junho",
  "body": "Olá Maria,\n\nA tarefa Lançamento Junho vence em 2026-06-25.",
  "status": "pending",
  "scheduled_at": "2026-06-20T09:00:00",
  "sent_at": null
}
```

### 9.3 Processar envio

```http
POST /notification-queue/42/send
```

Resposta:
```json
{
  "id": 42,
  "status": "sent",
  "sent_at": "2026-06-20T09:00:03"
}
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Modelagem inicial de NotificationTemplate e NotificationQueue. |
