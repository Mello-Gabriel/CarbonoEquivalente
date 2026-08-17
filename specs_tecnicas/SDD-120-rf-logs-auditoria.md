# SDD-120 — RF: Logs de Auditoria

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-120 |
| Título | RF: Logs de Auditoria |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE manipula dados sensíveis e sujeitos a auditoria externa. Sem logs de auditoria acessíveis e consultáveis:

- Não é possível identificar *quem* alterou um fator de emissão, indicador ou registro de consumo e *quando*.
- Mudanças indevidas em valores críticos passam despercebidas.
- Auditores e administradores perdem tempo reconstruindo manualmente a história de cada registro.
- Usuários comuns não conseguem visualizar o histórico das próprias ações nem das entidades sob sua responsabilidade.

### 1.2 Solução

Disponibilizar, a partir das tabelas `audit_event` e `audit_trail` definidas na [SDD-015 — Modelagem de Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md), uma funcionalidade de logs de auditoria que:

- Registre automaticamente toda ação relevante do usuário (CRUD, cálculo, deploy, login/logout).
- Permita visualizar o histórico de uma entidade específica.
- Permita visualizar as ações realizadas por um usuário específico.
- Ofereça filtros por data, ação, entidade e usuário.
- Restrinja o acesso conforme o perfil do usuário logado.

## 2. Comportamento Esperado

### 2.1 Funcionalidades

#### 2.1.1 Registro automático de ações

Toda ação abaixo deve gerar automaticamente pelo menos um registro em `audit_event`:

- Criação, atualização ou exclusão de entidades mestre ou transacionais.
- Cálculo de emissões (`POST /emission-records/{id}/calculate`).
- Deploy de indicadores e geração de instâncias `local_indicator`.
- Login e logout no sistema.
- Associação ou remoção de usuários a perfis, BUs e indicadores locais.
- Validação ou reprovação de registros de consumo.

Quando a ação envolver mudança de estado de uma entidade, deve ser gerado também um registro em `audit_trail` contendo o estado anterior e o novo estado.

#### 2.1.2 Visualização por entidade

A partir da tela de detalhe de uma entidade (ex.: fator de emissão, indicador, registro de consumo), o usuário poderá abrir um painel de "Histórico de Auditoria" listando todos os `audit_trail` vinculados a essa entidade, ordenados do mais recente para o mais antigo.

#### 2.1.3 Visualização por usuário

O sistema deve disponibilizar uma tela centralizada de "Logs de Auditoria" onde seja possível listar:

- Todas as ações (`audit_event`) de um usuário.
- Todas as mudanças de estado (`audit_trail`) originadas por um usuário.

#### 2.1.4 Filtros

A tela de logs e os endpoints de consulta devem suportar filtros combináveis:

- **Data:** `timestamp_from` e `timestamp_to` (data/hora início e fim).
- **Ação:** `create`, `update`, `delete`, `calculate`, `deploy`, `login`, `logout`, `approve`, `reject`, etc.
- **Entidade:** `entity_type` (ex.: `emission_factor`, `global_indicator`, `emission_record`) e `entity_id`.
- **Usuário:** `user_id` ou busca por nome/e-mail.

### 2.2 Regras de Negócio

- Os registros de auditoria são **imutáveis**; não podem ser editados nem excluídos por nenhum usuário via interface ou API.
- O registro de auditoria deve ser executado de forma que uma falha na gravação do log **não aborte** a operação principal (falha graceful).
- Quando o sistema ainda não possuir autenticação, `user_id` poderá ser nulo nos eventos; após a autenticação estar ativa, todo evento deve registrar o `user_id` do usuário logado.
- O `ip_address` do solicitante deve ser capturado quando disponível.
- **Visibilidade para responsáveis pelo indicador local:** usuários associados a um `LocalIndicator` (via `user_local_indicator`, como preenchedor e/ou validador) podem **visualizar o histórico de auditoria daquele indicador local** e dos seus registros de consumo e evidências, mesmo sem perfil de administrador/auditor. Essa visualização é apresentada em um **painel retrátil (mostra/oculta)** na tela do indicador local, conforme a Descrição de funcionalidades. O acesso continua restrito ao próprio escopo (apenas os indicadores aos quais o usuário está associado).
- Eventos de login bem-sucedido e logout devem sempre gerar `audit_event` com `action = login` e `action = logout`, respectivamente.
- Ações em lote (ex.: deploy de múltiplos indicadores) devem gerar um `audit_event` para o lote e `audit_trail` individuais para cada entidade afetada.

### 2.3 Fluxos Principais

#### 2.3.1 Consulta centralizada de logs

1. Usuário acessa a tela "Logs de Auditoria".
2. O sistema apresenta filtros por data, ação, entidade e usuário.
3. Usuário aplica os filtros desejados.
4. O sistema consulta `audit_event` e `audit_trail` e retorna os registros paginados.
5. Usuário pode expandir um registro para ver detalhes e, no caso de `audit_trail`, o diff entre estados.

#### 2.3.2 Histórico de uma entidade

1. Usuário acessa a tela de detalhe de uma entidade.
2. Usuário clica em "Ver histórico de auditoria".
3. O sistema consulta `audit_trail` filtrando por `entity_type` e `entity_id`.
4. O sistema exibe a linha do tempo de alterações.

#### 2.3.3 Histórico de um usuário

1. Administrador ou auditor acessa a tela de detalhe de um usuário.
2. Usuário clica na aba "Logs de Auditoria".
3. O sistema consulta `audit_event` e `audit_trail` filtrando por `user_id`.
4. O sistema exibe a lista de ações realizadas pelo usuário.

### 2.4 Fluxos de Erro

- Usuário sem permissão de auditoria tenta acessar os logs → retorna HTTP 403.
- Usuário comum tenta consultar logs de outro usuário → retorna HTTP 403, salvo se for administrador local/geral ou auditor.
- Filtro com `timestamp_from` maior que `timestamp_to` → retorna HTTP 422 com mensagem de validação.
- `entity_type` informado sem `entity_id` (ou vice-versa) → o filtro do parâmetro preenchido é aplicado isoladamente; não é erro.
- Falha ao gravar auditoria durante uma operação → a operação principal prossegue e o erro é registrado em log de aplicação.

## 3. API / Interface

### 3.1 Endpoints

#### 3.1.1 Eventos de auditoria

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/audit-events` | Lista eventos de auditoria com filtros e paginação. |
| `GET` | `/audit-events/{id}` | Detalha um evento específico. |
| `GET` | `/users/{id}/audit-events` | Lista eventos de auditoria de um usuário específico. |

#### 3.1.2 Trails de auditoria

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| `GET` | `/audit-trails` | Lista mudanças de estado com filtros e paginação. |
| `GET` | `/audit-trails/{id}` | Detalha uma mudança de estado específica. |
| `GET` | `/users/{id}/audit-trails` | Lista mudanças de estado originadas por um usuário. |
| `GET` | `/local-indicators/{id}/audit-trails` | Lista o histórico de auditoria de um indicador local e de seus registros/evidências. Acessível aos responsáveis associados (via `user_local_indicator`), além de administradores e auditores. |

### 3.2 Parâmetros de consulta

Todos os endpoints de listagem suportam:

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `user_id` | `integer` | Filtra pelo identificador do usuário. |
| `action` | `string` | Filtra pelo tipo de ação (ex.: `create`, `update`, `delete`, `calculate`). |
| `entity_type` | `string` | Filtra pelo nome da entidade afetada. |
| `entity_id` | `integer` | Filtra pelo identificador da entidade afetada. |
| `timestamp_from` | `datetime` | Limite inferior do período (inclusive). |
| `timestamp_to` | `datetime` | Limite superior do período (inclusive). |
| `page` | `integer` | Número da página (padrão: 1). |
| `page_size` | `integer` | Tamanho da página (padrão: 50, máximo: 200). |

### 3.3 Schemas

#### AuditEventResponse

```json
{
  "id": 1,
  "user_id": 42,
  "action": "update",
  "entity_type": "emission_factor",
  "entity_id": 7,
  "ip_address": "192.168.1.10",
  "metadata": { "source": "web" },
  "timestamp": "2026-06-15T14:30:00Z"
}
```

#### AuditTrailResponse

```json
{
  "id": 1,
  "user_id": 42,
  "action": "update",
  "entity_type": "emission_factor",
  "entity_id": 7,
  "previous_state": { "value": 0.5, "year": 2024 },
  "new_state": { "value": 0.55, "year": 2024 },
  "ip_address": "192.168.1.10",
  "timestamp": "2026-06-15T14:35:00Z"
}
```

### 3.4 Telas

#### 3.4.1 Tela central "Logs de Auditoria"

- **Caminho sugerido:** `/auditoria/logs`
- **Filtros:** data/hora início e fim, ação, tipo de entidade, ID da entidade, usuário.
- **Listagem:** tabela paginada com colunas `timestamp`, `usuário`, `ação`, `entidade`, `ID da entidade`.
- **Ação:** ao clicar em uma linha, exibe modal com detalhes do evento e, quando aplicável, o diff entre `previous_state` e `new_state`.

#### 3.4.2 Painel de histórico na tela de entidade

- Botão ou aba "Histórico" nas telas de detalhe de entidades auditáveis.
- Lista exclusivamente os `audit_trail` da entidade em questão.
- Permite visualizar quem alterou, quando e qual foi a mudança.

#### 3.4.3 Painel retrátil de logs no indicador local

- Na tela do `LocalIndicator`, um painel **"Logs de Auditoria"** que mostra/oculta o histórico do indicador, dos seus registros de consumo e evidências.
- Disponível aos usuários associados ao indicador (preenchedores/validadores via `user_local_indicator`), além de administradores e auditores.

#### 3.4.4 Aba "Logs" na tela de usuário

- Disponível para administradores gerais, administradores locais e auditores.
- Lista os `audit_event` e `audit_trail` do usuário selecionado.
- Respeita o mesmo controle de acesso da tela central.

## 4. Indicações de Testes

### 4.1 Registro automático

- Criar um fator de emissão → verificar geração de `audit_event` e `audit_trail` com `action = create`.
- Atualizar um indicador → verificar `audit_trail` com `previous_state` e `new_state` preenchidos.
- Excluir uma entidade → verificar `audit_trail` com `new_state = null`.
- Calcular emissões → verificar `audit_event` vinculado ao `emission_record`.
- Realizar login/logout → verificar `audit_event` correspondente.

### 4.2 Filtros e paginação

- Aplicar filtro por `timestamp_from` e `timestamp_to` e validar que apenas registros do período são retornados.
- Aplicar filtro por `entity_type` + `entity_id` e validar histórico exclusivo da entidade.
- Aplicar filtro por `user_id` e validar apenas ações do usuário.
- Validar paginação com `page` e `page_size`.

### 4.3 Permissões

- Auditor acessa logs de qualquer usuário → 200.
- Administrador geral acessa logs de qualquer usuário → 200.
- Administrador local acessa logs de usuários de BUs sob sua gestão → 200.
- Usuário comum acessa logs de outro usuário → 403.
- Usuário sem autenticação acessa endpoints de auditoria → 401.

### 4.4 Imutabilidade

- Tentativa de `PUT /audit-events/{id}` → 405.
- Tentativa de `DELETE /audit-events/{id}` → 405.
- Tentativa de `PUT /audit-trails/{id}` → 405.
- Tentativa de `DELETE /audit-trails/{id}` → 405.

### 4.5 Edge cases

- `user_id` nulo em eventos históricos não quebra a listagem.
- `metadata` e estados JSON grandes são exibidos sem truncamento.
- Falha ao gravar auditoria não impede a operação principal.
- Período invertido (`timestamp_from` > `timestamp_to`) retorna erro de validação.

## 5. Critérios de Aceitação

- [ ] Toda ação crítica (CRUD, cálculo, deploy, login/logout, validação) gera `audit_event`.
- [ ] Toda mudança de estado em entidade gera `audit_trail` com estados anterior e posterior.
- [ ] Existe endpoint e tela para consulta centralizada de logs com filtros por data, ação, entidade e usuário.
- [ ] É possível visualizar o histórico de auditoria a partir da tela de detalhe de uma entidade.
- [ ] É possível visualizar as ações de um usuário a partir da tela de detalhe do usuário.
- [ ] Os registros de auditoria são imutáveis via API e interface.
- [ ] O acesso aos logs respeita o perfil do usuário logado.
- [ ] Falha na gravação de auditoria não quebra a operação principal.
- [ ] A listagem é paginada e ordenada cronologicamente do mais recente para o mais antigo.

## 6. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md) — glossário e convenções.
- [SDD-015 — Modelagem de Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md) — tabelas `audit_event` e `audit_trail`.
- [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md) — autenticação, perfis e permissões.
- [SDD-101 a SDD-114](./SDD-101-rf-cadastro-escopos-categorias.md) — funcionalidades cujas ações serão auditadas.

## 7. Decisões de Design

- **Duas fontes de consulta:** `audit_event` para ações e `audit_trail` para mudanças de estado. A tela central pode apresentar ambos de forma unificada ou em abas separadas.
- **Filtros combináveis:** permitem auditorias pontuais (entidade específica) e amplas (período + ação).
- **Acesso baseado em perfil:** apenas administradores e auditores têm visibilidade ampla; usuários comuns veem apenas seus próprios logs e histórico de entidades que podem acessar.
- **Imutabilidade via API:** endpoints de escrita para auditoria não são expostos, garantindo integridade do histórico.
- **Falha graceful:** o registro de auditoria é tratado de forma independente da transação principal para não comprometer a operação do usuário.

## 8. Exemplos

### 8.1 Requisição de listagem filtrada

```http
GET /audit-trails?entity_type=emission_factor&entity_id=7&timestamp_from=2026-06-01T00:00:00&timestamp_to=2026-06-30T23:59:59&page=1&page_size=20
```

### 8.2 Resposta de listagem

```json
{
  "items": [
    {
      "id": 3,
      "user_id": 42,
      "action": "update",
      "entity_type": "emission_factor",
      "entity_id": 7,
      "previous_state": { "value": 0.5, "year": 2024 },
      "new_state": { "value": 0.55, "year": 2024 },
      "ip_address": "192.168.1.10",
      "timestamp": "2026-06-15T14:35:00Z"
    },
    {
      "id": 1,
      "user_id": 42,
      "action": "create",
      "entity_type": "emission_factor",
      "entity_id": 7,
      "previous_state": null,
      "new_state": { "value": 0.5, "year": 2024 },
      "ip_address": "192.168.1.10",
      "timestamp": "2026-06-10T09:15:00Z"
    }
  ],
  "total": 2,
  "page": 1,
  "page_size": 20
}
```

### 8.3 Evento de login

```json
{
  "id": 105,
  "user_id": 42,
  "action": "login",
  "entity_type": null,
  "entity_id": null,
  "ip_address": "2001:0db8:85a3::8a2e:0370:7334",
  "metadata": { "provider": "microsoft-entra-id" },
  "timestamp": "2026-06-15T08:00:00Z"
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do requisito funcional de logs de auditoria. |
