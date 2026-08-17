# SDD-108 — RF: Gestão de Indicadores Locais

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-108 |
| Título | RF: Gestão de Indicadores Locais |
| Versão | 2.1 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE é composto por indicadores globais (templates) que precisam ser instanciados por unidade de negócio (BU) e tecnologia para operação real (`LocalIndicator`). Sem uma gestão clara dessas instâncias locais:

- Não fica evidente quem é responsável por preencher ou validar cada indicador em cada BU.
- A criação de tarefas mensais depende de ação manual do gestor, aumentando o risco de atrasos e esquecimentos.
- Usuários podem ser designados para indicadores de BUs às quais não têm acesso.
- A substituição de um responsável exige reconfiguração pontual e não gera tarefas retroativas para períodos em aberto.
- Não há rastro auditável de quem criou, alterou ou associou usuários a um indicador local.

### 1.2 Solução

Disponibilizar um módulo funcional para gestão de indicadores locais que permita:

- Criar, visualizar, editar e desativar instâncias `LocalIndicator` a partir de indicadores globais (`GlobalIndicator`).
- Associar usuários a cada `LocalIndicator` como **preenchedor** (`can_fill`) e/ou **validador** (`can_validate`).
- Gerar automaticamente tarefas de preenchimento e validação para os períodos de reporte abertos sempre que uma associação ativa for criada ou atualizada.
- Registrar auditoria das ações e, quando configurado, notificar os usuários designados.

## 2. Comportamento Esperado

### 2.1 Funcionalidades

#### Gestão de LocalIndicator

- Listar instâncias `LocalIndicator` com filtros por BU, tecnologia, indicador base e status.
- Criar uma instância a partir de um `GlobalIndicator` (deploy), informando BU e tecnologia.
- Editar dados operacionais da instância (nome local, descrição, status ativo/inativo).
- Desativar uma instância, impedindo novas tarefas mas preservando histórico.
- Excluir uma instância apenas quando não houver registros de emissão, evidências, associações ou tarefas vinculadas.

#### Associação de Usuários a LocalIndicator

- Listar usuários disponíveis para associação, respeitando o acesso à BU do indicador.
- Vincular um usuário a um `LocalIndicator` como preenchedor e/ou validador.
- Permitir múltiplos preenchedores e múltiplos validadores por instância.
- Permitir que o mesmo usuário seja preenchedor e validador da mesma instância, mantendo um único vínculo com ambas as flags ativas.
- Editar as permissões de preenchimento/validação de uma associação existente.
- Inativar ou remover uma associação; tarefas já geradas não são excluídas.

#### Geração Automática de Tarefas

- Ao criar ou reativar uma associação `user_local_indicator` ativa, o sistema verifica os períodos de reporte com status `"open"`.
- Para cada período aberto:
  - Se `can_fill = 1`, cria uma tarefa do tipo `"fill"` quando ainda não existir.
  - Se `can_validate = 1`, cria uma tarefa do tipo `"validate"` quando ainda não existir.
- A geração não cria tarefas para períodos `"closed"` ou `"locked"`.
- A geração não duplica tarefas já existentes para a mesma associação/período/tipo.
- O sistema retorna a quantidade de tarefas criadas por tipo.

#### Notificações e Auditoria

- Cada criação, edição, ativação/inativação de `LocalIndicator` e cada criação/alteração de associação geram evento de auditoria.
- Quando houver templates ativos, o sistema pode enfileirar notificação por e-mail ao usuário recém-associado.

### 2.2 Regras de Negócio

- Uma instância `LocalIndicator` pertence obrigatoriamente a uma BU, uma tecnologia e a um indicador base.
- A combinação (`global_indicator_id`, `business_unit_id`, `technology_id`) deve ser única por instância, salvo quando o modelo permitir múltiplas instâncias com nomes distintos.
- Apenas usuários ativos (`is_active = 1`) podem ser associados a indicadores locais.
- O usuário associado deve ter vínculo ativo à BU do `LocalIndicator`.
- A combinação (`user_id`, `local_indicator_id`) deve ser única na associação.
- Pelo menos uma das flags (`can_fill`, `can_validate`) deve ser verdadeira para o vínculo ser válido.
- Ao atualizar uma associação inativa para ativa, o sistema executa a geração automática de tarefas para períodos abertos.
- Ao alterar as flags de uma associação ativa, o sistema cria apenas as tarefas correspondentes às novas permissões, sem duplicar as existentes.
- A remoção de uma associação não exclui tarefas históricas, mas impede novas gerações.
- A desativação de um `LocalIndicator` impede novas associações e novas gerações de tarefas.

### 2.3 Fluxos Principais

#### Fluxo 1 — Deploy de um indicador local

1. O administrador acessa a tela de gestão de indicadores locais.
2. Seleciona o indicador base (`GlobalIndicator`), a BU e a tecnologia.
3. Informa o nome local e demais dados operacionais.
4. O sistema valida a unicidade e cria o `LocalIndicator`.
5. O sistema registra o evento de auditoria.

#### Fluxo 2 — Associar preenchedor a um LocalIndicator

1. O administrador/local admin acessa o detalhe do `LocalIndicator`.
2. Na aba "Responsáveis", seleciona um usuário e marca "Pode preencher".
3. O sistema verifica se o usuário está ativo e possui acesso à BU.
4. O sistema persiste a associação com `can_fill = 1`.
5. O sistema gera automaticamente tarefas `"fill"` para os períodos de reporte abertos.
6. O sistema registra auditoria e, se configurado, enfileira notificação ao usuário.

#### Fluxo 3 — Associar validador a um LocalIndicator

1. O administrador/local admin acessa o detalhe do `LocalIndicator`.
2. Na aba "Responsáveis", seleciona um usuário e marca "Pode validar".
3. O sistema verifica se o usuário está ativo e possui acesso à BU.
4. O sistema persiste a associação com `can_validate = 1`.
5. O sistema gera automaticamente tarefas `"validate"` para os períodos de reporte abertos.
6. O sistema registra auditoria e, se configurado, enfileira notificação ao usuário.

#### Fluxo 4 — Regenerar tarefas para um LocalIndicator

1. O administrador/local admin aciona a ação "Gerar tarefas" no detalhe do `LocalIndicator`.
2. O sistema busca as associações ativas do indicador.
3. Para cada período aberto, cria as tarefas `"fill"` e/ou `"validate"` faltantes.
4. O sistema retorna o resumo de tarefas criadas.

### 2.4 Fluxos Alternativos

- O usuário já possui associação com o `LocalIndicator`: o sistema permite apenas alterar as flags ou reativar o vínculo.
- O usuário perde acesso à BU: associações existentes permanecem, mas o sistema bloqueia novas associações até que o acesso seja restabelecido.
- Não há períodos abertos: a associação é persistida sem geração de tarefas; tarefas serão criadas quando novos períodos forem abertos ou mediante regeneração manual.

### 2.5 Fluxos de Erro

- Tentar criar `LocalIndicator` duplicado para a mesma BU/tecnologia/indicador → erro 409.
- Tentar associar usuário inativo → erro 422.
- Tentar associar usuário sem acesso à BU do indicador → erro 422.
- Tentar criar associação sem `can_fill` e sem `can_validate` → erro 422.
- Tentar duplicar associação (`user_id`, `local_indicator_id`) → erro 409.
- `LocalIndicator`, usuário ou BU inexistente → erro 404.
- Tentar excluir `LocalIndicator` com registros, evidências, associações ou tarefas vinculados → erro 409.

## 3. API / Interface

### 3.1 Endpoints

#### LocalIndicator

| Endpoint | Descrição |
|----------|-----------|
| `GET /local-indicatorss` | Lista instâncias `LocalIndicator`. Filtros: `global_indicator_id`, `business_unit_id`, `technology_id`, `is_active`. |
| `POST /local-indicatorss` | Cria uma instância a partir de um indicador base (deploy). |
| `GET /local-indicatorss/{id}` | Retorna detalhes da instância, incluindo associações de usuários. |
| `PUT /local-indicatorss/{id}` | Atualiza dados operacionais da instância. |
| `DELETE /local-indicatorss/{id}` | Remove a instância se não houver dependências. |
| `POST /local-indicatorss/{id}/activate` | Reativa uma instância inativa. |
| `POST /local-indicatorss/{id}/deactivate` | Desativa uma instância ativa. |

#### Associações usuário-LocalIndicator

| Endpoint | Descrição |
|----------|-----------|
| `GET /local-indicatorss/{id}/assignments` | Lista associações de usuários ao `LocalIndicator`. |
| `POST /local-indicator-assignments` | Cria associação usuário-`LocalIndicator` e dispara geração automática de tarefas. |
| `PUT /local-indicator-assignments/{id}` | Atualiza flags de preenchimento/validação e status ativo. |
| `DELETE /local-indicator-assignments/{id}` | Remove a associação (tarefas existentes preservadas). |
| `POST /local-indicator-assignments/{id}/generate-tasks` | Gera tarefas pendentes para a associação nos períodos abertos. |
| `POST /local-indicatorss/{id}/generate-tasks` | Gera tarefas pendentes para todas as associações ativas do indicador. |

### 3.2 Telas

- **Configuração > Indicadores > Indicadores Locais:** grade com indicador base, BU, tecnologia, status e ações.
- **Detalhe do LocalIndicator:** abas "Dados", "Responsáveis", "Tarefas" e "Evidências".
- **Aba Responsáveis:** lista de preenchedores e validadores, com ações de editar/inativar/remover.
- **Modal de Associação:** seleção de usuário, checkboxes "Pode preencher" e "Pode validar", com validação de acesso à BU.
- **Ação Gerar Tarefas:** botão visível para perfis administrativos quando houver períodos abertos.

### 3.3 Schemas

- `LocalIndicatorCreate`: `global_indicator_id`, `business_unit_id`, `technology_id`, `name`, `description`, `is_active`.
- `LocalIndicatorUpdate`: `name`, `description`, `is_active`.
- `LocalIndicatorResponse`: `id`, `global_indicator_id`, `business_unit_id`, `technology_id`, `name`, `description`, `is_active`, `created_at`, `updated_at`.
- `LocalIndicatorAssignmentCreate`: `user_id`, `local_indicator_id`, `can_fill`, `can_validate`.
- `LocalIndicatorAssignmentUpdate`: `can_fill`, `can_validate`, `is_active`.
- `LocalIndicatorAssignmentResponse`: `id`, `user_id`, `local_indicator_id`, `can_fill`, `can_validate`, `is_active`, `created_at`, `updated_at`, `user` (resumo).
- `TaskGenerationResponse`: `created_fill`, `created_validate`, `total`.

## 4. Indicações de Testes

### 4.1 Deploy de LocalIndicator

- Criar instância com dados válidos → retorna 201.
- Criar instância duplicada para mesma BU/tecnologia/indicador → retorna 409.
- Criar instância para indicador base inexistente → retorna 404.
- Desativar instância → status atualizado e novas associações bloqueadas.
- Excluir instância sem dependências → retorna 204.
- Excluir instância com registros/evidências/associações → retorna 409.

### 4.2 Associação de Usuários

- Associar preenchedor válido → retorna 201 e `can_fill = 1`.
- Associar validador válido → retorna 201 e `can_validate = 1`.
- Associar usuário como ambos → retorna 201 com ambas as flags ativas.
- Associar usuário inativo → retorna 422.
- Associar usuário sem acesso à BU → retorna 422.
- Associar sem `can_fill` e sem `can_validate` → retorna 422.
- Duplicar associação (`user_id`, `local_indicator_id`) → retorna 409.
- Atualizar flags de associação ativa → valores persistidos.
- Remover associação → retorna 204; tarefas existentes permanecem.

### 4.3 Geração Automática de Tarefas

- Criar associação com período aberto existente gera tarefas `"fill"` e/ou `"validate"`.
- Criar associação sem períodos abertos não gera tarefas.
- Reativar associação inativa gera tarefas para períodos abertos.
- Atualizar flags adiciona apenas as tarefas correspondentes às novas permissões.
- Re-executar geração não cria duplicatas.
- Não gera tarefas para períodos `"closed"` ou `"locked"`.
- Associação de indicador inativo não gera tarefas.

### 4.4 Integração com Workflow

- Tarefas geradas seguem o fluxo de preenchimento e validação definido em [SDD-118](./SDD-118-rf-tarefas-preenchimento-validacao.md).
- Ações de associação/geração são registradas em `audit_event` conforme [SDD-015](./SDD-015-modelagem-logs-auditoria.md).
- Notificações por e-mail são enfileiradas conforme [SDD-018](./SDD-018-modelagem-notificacoes-email.md), quando houver template ativo.

## 5. Critérios de Aceitação

- [ ] Interface permite listar, criar, editar, ativar/inativar e excluir instâncias `LocalIndicator` respeitando dependências.
- [ ] Interface permite associar usuários a um `LocalIndicator` como preenchedor e/ou validador.
- [ ] Um `LocalIndicator` aceita múltiplos preenchedores e múltiplos validadores.
- [ ] O sistema impede associação de usuários inativos ou sem acesso à BU do indicador.
- [ ] Vínculos duplicados (`user_id`, `local_indicator_id`) são rejeitados.
- [ ] Ao criar ou reativar uma associação ativa, o sistema gera automaticamente tarefas para os períodos de reporte abertos.
- [ ] A geração automática não duplica tarefas existentes e respeita o status dos períodos.
- [ ] A remoção de uma associação não exclui tarefas históricas.
- [ ] A desativação de um `LocalIndicator` impede novas associações e novas gerações de tarefas.
- [ ] Cada operação de deploy, alteração de instância e associação de usuários gera registro de auditoria.
- [ ] Notificações por e-mail são enfileiradas para usuários recém-associados quando houver template configurado.

## 6. Dependências

- [SDD-002 — Modelagem de Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-008 — Modelagem de Indicadores](./SDD-008-modelagem-indicadores.md)
- [SDD-009 — Modelagem de Registros de Consumo e Resultados](./SDD-009-modelagem-registros-resultados.md)
- [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-012 — Modelagem de Associações Usuário-BU e Usuário-LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)
- [SDD-013 — Modelagem de Tarefas de Preenchimento e Validação](./SDD-013-modelagem-tarefas-preenchimento-validacao.md)
- [SDD-014 — Modelagem de Evidências](./SDD-014-modelagem-evidencias.md)
- [SDD-015 — Modelagem de Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)
- [SDD-017 — Modelagem de Períodos e Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md)
- [SDD-018 — Modelagem de Notificações e E-mail](./SDD-018-modelagem-notificacoes-email.md)
- [SDD-118 — RF: Tarefas de Preenchimento e Validação](./SDD-118-rf-tarefas-preenchimento-validacao.md)

## 7. Decisões de Design

- **Deploy explícito de `LocalIndicator`:** a instância local é criada a partir do indicador base, mantendo a separação entre molde global e operação por BU/tecnologia.
- **Associação centralizada no detalhe do indicador:** a tela de responsáveis do `LocalIndicator` torna explícito quem preenche e quem valida cada instância.
- **Vínculo único por usuário e indicador:** um único registro `user_local_indicator` armazena ambas as permissões, simplificando a manutenção e evitando duplicidade.
- **Geração automática ao associar:** reduz a carga operacional do gestor e garante que novos responsáveis recebam imediatamente as tarefas pendentes dos períodos em aberto.
- **Geração idempotente:** re-executar a geração cria apenas as tarefas faltantes, preservando histórico e status já existentes.
- **Não exclusão em cascata de tarefas:** mantém o histórico de responsabilidades mesmo após a remoção de uma associação.
- **Auditoria em todas as operações:** garante rastreabilidade de deploy, alterações de instância e designação de responsáveis.
- **Notificações desacopladas:** o enfileiramento de e-mails é opcional e depende de templates ativos, sem bloquear a operação principal.

## 8. Exemplos

### 8.1 Deploy de um indicador local

```http
POST /local-indicatorss
Content-Type: application/json

{
  "global_indicator_id": 10,
  "business_unit_id": 5,
  "technology_id": 3,
  "name": "Consumo de diesel - Fábrica Norte",
  "description": "Indicador local de consumo de diesel para a frota da Fábrica Norte.",
  "is_active": 1
}
```

### 8.2 Associar preenchedor e validador a um LocalIndicator

```http
POST /local-indicator-assignments
Content-Type: application/json

{
  "user_id": 42,
  "local_indicator_id": 18,
  "can_fill": 1,
  "can_validate": 1
}
```

Resposta:

```json
{
  "id": 101,
  "user_id": 42,
  "local_indicator_id": 18,
  "can_fill": 1,
  "can_validate": 1,
  "is_active": 1,
  "created_at": "2026-06-15T10:00:00Z",
  "tasks_generated": {
    "created_fill": 1,
    "created_validate": 1,
    "total": 2
  }
}
```

### 8.3 Regenerar tarefas para um LocalIndicator

```http
POST /local-indicatorss/18/generate-tasks
```

Resposta:

```json
{
  "created_fill": 3,
  "created_validate": 2,
  "total": 5
}
```

### 8.4 Listar responsáveis de um LocalIndicator

```http
GET /local-indicatorss/18/assignments
```

Resposta:

```json
[
  {
    "id": 101,
    "user_id": 42,
    "local_indicator_id": 18,
    "can_fill": 1,
    "can_validate": 1,
    "is_active": 1,
    "user": {
      "id": 42,
      "name": "João Silva",
      "email": "joao.silva@empresa.com"
    }
  },
  {
    "id": 102,
    "user_id": 43,
    "local_indicator_id": 18,
    "can_fill": 0,
    "can_validate": 1,
    "is_active": 1,
    "user": {
      "id": 43,
      "name": "Maria Souza",
      "email": "maria.souza@empresa.com"
    }
  }
]
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 2.0 | 2026-06-15 | Especificação inicial de gestão, deploy e geração de indicadores e instâncias. |
| 2.1 | 2026-06-15 | Adicionada associação de usuários a indicadores locais, telas/endpoints para preenchedores e validadores, geração automática de tarefas ao associar, integração com auditoria e notificações. |
