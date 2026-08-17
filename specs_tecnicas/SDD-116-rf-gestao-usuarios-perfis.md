# SDD-116 — RF: Gestão de Usuários e Perfis

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-116 |
| Título | RF: Gestão de Usuários e Perfis |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE exige controle rigoroso de quem pode lançar, validar, aprovar e consultar dados. Sem uma gestão centralizada de usuários e perfis:

- Não há rastreabilidade de responsáveis pelos registros de emissão.
- Usuários de uma unidade de negócio podem acessar dados de outras unidades.
- Ações críticas (exclusão de fatores de emissão, aprovação de registros) ficam disponíveis para qualquer pessoa autenticada.
- A administração de acesso é feita de forma ad hoc, dificultando auditorias e revisões de conformidade.

### 1.2 Solução

Disponibilizar uma funcionalidade de gestão de usuários e perfis que permita:

- Cadastrar, visualizar, editar e desativar usuários.
- Atribuir um ou mais perfis (`preenchedor`, `validador`, `admin_local`, `admin_geral`, `mantenedor`, `auditor`) a cada usuário.
- Vincular usuários a uma ou mais unidades de negócio (BUs), com papel opcional por BU.
- Configurar permissões granulares por perfil, permitindo perfis customizados além dos perfis padrão.
- Bloquear autenticação e ações de usuários desativados.

A gestão é realizada por administradores gerais e, parcialmente, por administradores locais dentro das BUs que administram.

## 2. Comportamento Esperado

### 2.1 Funcionalidades

#### Gestão de Usuários

- Listar usuários com filtros por nome, e-mail, perfil e status (`ativo`/`inativo`).
- Visualizar detalhes de um usuário, incluindo perfis atribuídos e BUs vinculadas.
- Criar usuário manualmente informando `entra_id`, `email`, `name` e status.
- Editar dados básicos (`name`, `email`) e status (`is_active`) de um usuário.
- Desativar usuário sem remover seu histórico de ações no sistema.
- Reativar usuário previamente desativado.
- Remover usuário apenas quando não houver registros de emissão, resultados ou trilhas de auditoria vinculados como criador/alterador.

#### Ativação e Desativação

- Usuário ativo (`is_active = 1`) pode autenticar-se e executar ações conforme seus perfis e BUs.
- Usuário inativo (`is_active = 0`) não consegue autenticar-se nem executar ações protegidas.
- A desativação não remove vínculos com perfis nem BUs, apenas impede o acesso.
- Apenas administradores gerais podem reativar usuários.

#### Associação a Unidades de Negócio

- Vincular um usuário a uma ou mais BUs.
- Definir um papel opcional por BU (`role_in_bu`), como `responsável` ou `delegado`.
- Usuários com perfis operacionais só visualizam e editam dados das BUs associadas.
- Usuários com perfil `admin_geral` acessam todas as BUs sem vínculo explícito.
- Administradores locais só podem vincular usuários às BUs que administram.

#### Perfis e Permissões

- Perfis padrão do sistema:
  - `preenchedor`: lança e edita registros de consumo nas BUs autorizadas.
  - `validador`: revisa, aprova e reprova registros de consumo e evidências.
  - `admin_local`: gerencia usuários, indicadores locais e configurações dentro das BUs atribuídas.
  - `admin_geral`: acesso irrestrito a configurações globais e a todas as BUs.
  - `mantenedor`: cadastra e atualiza tabelas de referência (fatores de emissão, conversões, gases, GWP).
  - `auditor`: acesso somente leitura a relatórios, registros, evidências e logs de auditoria.
- Perfis do sistema (`is_system = 1`) não podem ser editados nem excluídos.
- É possível criar perfis customizados (`is_system = 0`) com conjuntos específicos de permissões.
- Permissões são definidas por recurso (`resource`) e ação (`action`), como `emission_record:create` ou `user:manage`.

### 2.2 Regras de Negócio

- O `email` de um usuário deve ser único no sistema.
- O `entra_id` deve ser único no sistema e imutável após a criação.
- Um usuário pode ter zero ou mais perfis, mas sem perfil não acessa funcionalidades protegidas.
- A combinação (`user_id`, `role_id`) deve ser única.
- A combinação (`user_id`, `business_unit_id`) deve ser única.
- Um usuário não pode validar um registro ou evidência criada por ele próprio.
- Perfis `admin_geral` e `auditor` não dependem de vínculo com BU para acesso global ou de leitura, respectivamente.
- Administradores locais só podem gerenciar usuários e indicadores das BUs sob sua responsabilidade.

### 2.3 Fluxos Principais

#### Criação de Usuário

1. Administrador geral acessa a tela de usuários.
2. Informa `entra_id`, `email`, `name` e status.
3. Salva o usuário.
4. O sistema valida unicidade de `email` e `entra_id`.
5. O sistema cria o usuário e registra o evento na trilha de auditoria.

#### Atribuição de Perfil

1. Administrador geral acessa o detalhe do usuário.
2. Seleciona um ou mais perfis.
3. Salva a associação.
4. O sistema garante que a combinação usuário/perfil seja única.
5. O sistema registra quem concedeu o perfil (`granted_by`).

#### Vínculo com BU

1. Administrador geral ou admin_local acessa o detalhe do usuário.
2. Seleciona a BU e, opcionalmente, o papel na BU.
3. Salva o vínculo.
4. O sistema valida se o executor tem permissão sobre a BU.
5. O sistema registra quem realizou o vínculo (`assigned_by`).

#### Desativação de Usuário

1. Administrador geral acessa o detalhe do usuário.
2. Altera o status para `inativo`.
3. O sistema mantém vínculos e histórico, mas impede novas autenticações.
4. O sistema invalida sessões ativas do usuário.

### 2.4 Fluxos Alternativos e de Erro

- **Usuário já existe**: se `email` ou `entra_id` já estiverem cadastrados, retornar erro 409 com mensagem clara.
- **Perfil duplicado**: ao atribuir perfil já existente, retornar erro 409.
- **BU duplicada**: ao vincular BU já associada, retornar erro 409.
- **Permissão insuficiente**: administrador local tentando vincular usuário a BU fora do seu escopo retorna 403.
- **Tentativa de exclusão com dependências**: usuário com registros vinculados não pode ser excluído; recomenda-se desativação.
- **Tentativa de edição de perfil do sistema**: retornar 403.
- **Tentativa de autenticação de usuário inativo**: retornar 403.

## 3. API / Interface

### 3.1 Endpoints

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/users` | Lista usuários com filtros. |
| POST | `/users` | Cria usuário. |
| GET | `/users/{id}` | Detalha usuário, perfis e BUs. |
| PUT | `/users/{id}` | Atualiza dados básicos e status. |
| DELETE | `/users/{id}` | Remove usuário sem dependências. |
| POST | `/users/{id}/activate` | Reativa usuário. |
| POST | `/users/{id}/deactivate` | Desativa usuário. |
| GET | `/users/{id}/roles` | Lista perfis do usuário. |
| POST | `/users/{id}/roles` | Atribui perfil ao usuário. |
| DELETE | `/users/{id}/roles/{role_id}` | Remove perfil do usuário. |
| GET | `/users/{id}/business-units` | Lista BUs vinculadas ao usuário. |
| POST | `/users/{id}/business-units` | Vincula usuário a BU. |
| PUT | `/users/{id}/business-units/{business_unit_id}` | Atualiza papel do usuário na BU. |
| DELETE | `/users/{id}/business-units/{business_unit_id}` | Remove vínculo com BU. |
| GET | `/roles` | Lista perfis. |
| POST | `/roles` | Cria perfil customizado. |
| GET | `/roles/{id}` | Detalha perfil e permissões. |
| PUT | `/roles/{id}` | Atualiza descrição de perfil customizado. |
| DELETE | `/roles/{id}` | Remove perfil customizado. |
| GET | `/permissions` | Lista permissões. |
| POST | `/roles/{id}/permissions` | Associa permissões a perfil. |
| DELETE | `/roles/{id}/permissions/{permission_id}` | Remove permissão do perfil. |
| GET | `/auth/me` | Retorna usuário autenticado, perfis e BUs. |

### 3.2 Telas

- **Lista de Usuários**: tabela com nome, e-mail, perfis, BUs, status e ações (visualizar, editar, desativar/ativar).
- **Detalhe do Usuário**: abas de dados pessoais, perfis, BUs e histórico de auditoria.
- **Cadastro/Edição de Usuário**: formulário com `entra_id`, `email`, `name` e status.
- **Associação de Perfis**: seleção múltipla de perfis disponíveis.
- **Associação de BUs**: seleção de BUs e campo opcional de papel na BU.
- **Lista de Perfis**: tabela com nome, descrição, indicação de perfil do sistema e ações.
- **Detalhe do Perfil**: lista de permissões associadas e ação de adicionar/remover.
- **Lista de Permissões**: tabela com código, nome, recurso e ação.

### 3.3 Schemas

- `UserCreate`: `entra_id`, `email`, `name`, `is_active`.
- `UserUpdate`: `email`, `name`, `is_active`.
- `UserResponse`: `id`, `entra_id`, `email`, `name`, `is_active`, `created_at`, `updated_at`.
- `UserDetailResponse`: `UserResponse` + `roles` + `business_units`.
- `UserRoleAssign`: `role_id`.
- `UserBusinessUnitAssign`: `business_unit_id`, `role_in_bu`.
- `RoleCreate`: `name`, `description`.
- `RoleUpdate`: `description`.
- `RoleResponse`: `id`, `name`, `description`, `is_system`.
- `PermissionResponse`: `id`, `code`, `name`, `description`, `resource`, `action`.
- `RolePermissionAssign`: `permission_id`.
- `AuthMeResponse`: `id`, `email`, `name`, `roles`, `business_units`.

## 4. Indicações de Testes

### 4.1 CRUD de Usuários

- Criar usuário com dados válidos.
- Criar usuário com `email` duplicado → erro 409.
- Criar usuário com `entra_id` duplicado → erro 409.
- Editar nome e status de usuário existente.
- Desativar usuário e tentar autenticar → erro 403.
- Reativar usuário e confirmar acesso restaurado.
- Excluir usuário sem dependências.
- Tentar excluir usuário com registros vinculados → erro 409.

### 4.2 Atribuição de Perfis

- Atribuir múltiplos perfis a um usuário.
- Atribuir perfil duplicado → erro 409.
- Remover perfil de usuário.
- Tentar editar perfil do sistema → erro 403.
- Tentar excluir perfil do sistema → erro 403.

### 4.3 Associação a BUs

- Vincular usuário a uma BU com papel.
- Vincular usuário a mesma BU duas vezes → erro 409.
- Remover vínculo com BU.
- Administrador local vincula usuário apenas às BUs sob seu alcance.
- Administrador local tenta vincular usuário a BU fora do escopo → erro 403.

### 4.4 Autorização por Perfil

- `preenchedor` cria e edita registros, mas não valida.
- `validador` aprova/reprova registros e evidências.
- `admin_local` gerencia usuários e indicadores apenas em suas BUs.
- `admin_geral` acessa qualquer BU e gerencia configurações globais.
- `mantenedor` altera tabelas de referência.
- `auditor` visualiza dados e logs sem editar.
- Usuário sem perfil acessa endpoint protegido → erro 403.

### 4.5 Auditoria

- Cada criação, edição, ativação/desativação e associação de perfil/BU é registrada em log.
- Log contém usuário executor, data/hora, ação e estado anterior/posterior quando aplicável.

## 5. Critérios de Aceitação

- [ ] Tela de lista de usuários permite busca, filtros e paginação.
- [ ] É possível criar, editar, desativar, reativar e excluir usuários conforme as regras.
- [ ] Usuários inativos não conseguem autenticar-se nem executar ações.
- [ ] Perfis padrão (`preenchedor`, `validador`, `admin_local`, `admin_geral`, `mantenedor`, `auditor`) existem como seed.
- [ ] É possível atribuir e remover perfis de um usuário.
- [ ] É possível vincular e desvincular usuários a BUs, com papel opcional.
- [ ] Administradores locais só gerenciam usuários e BUs dentro de seu escopo.
- [ ] Perfis do sistema não podem ser editados nem excluídos.
- [ ] É possível criar perfis customizados e associar permissões granulares.
- [ ] Todas as alterações em usuários, perfis e vínculos são auditáveis.
- [ ] API protege endpoints sensíveis exigindo autenticação e permissões adequadas.

## 6. Dependências

- [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-012 — Modelagem de Associações Usuário-BU e LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)
- [SDD-002 — Modelagem de Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-013 — Modelagem de Tarefas de Preenchimento e Validação](./SDD-013-modelagem-tarefas-preenchimento-validacao.md)
- [SDD-015 — Modelagem de Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Autenticação delegada ao Microsoft Entra ID**: o sistema não armazena senhas; usuários são identificados por `entra_id`.
- **Just-in-time provisioning**: usuários podem ser criados automaticamente no primeiro login, mas a gestão de perfis e BUs exige atribuição manual por administrador.
- **RBAC + ABAC**: perfis agrupam permissões (RBAC) e o vínculo a BU adiciona controle baseado em atributo (ABAC).
- **Desativação em vez de exclusão**: usuários com histórico devem ser desativados para preservar rastreabilidade.
- **Perfis do sistema imutáveis**: garante consistência nas regras de negócio e simplifica atualizações futuras.
- **Flags como inteiros**: `is_active` e `is_system` seguem o padrão do modelo como 0/1, com recomendação futura de migração para `Boolean`.

## 8. Exemplos

### 8.1 Criação de Usuário

```http
POST /users
Content-Type: application/json

{
  "entra_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "maria.souza@empresa.com",
  "name": "Maria Souza",
  "is_active": 1
}
```

### 8.2 Atribuição de Perfil

```http
POST /users/42/roles
Content-Type: application/json

{
  "role_id": 3
}
```

### 8.3 Vínculo com BU

```http
POST /users/42/business-units
Content-Type: application/json

{
  "business_unit_id": 5,
  "role_in_bu": "responsável"
}
```

### 8.4 Desativação de Usuário

```http
POST /users/42/deactivate
```

### 8.5 Resposta do Endpoint `/auth/me`

```json
{
  "id": 42,
  "email": "maria.souza@empresa.com",
  "name": "Maria Souza",
  "roles": [
    { "id": 3, "name": "preenchedor" },
    { "id": 5, "name": "admin_local" }
  ],
  "business_units": [
    { "id": 5, "name": "Fábrica Norte", "role_in_bu": "responsável" },
    { "id": 7, "name": "Fábrica Sul", "role_in_bu": "delegado" }
  ]
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial da gestão de usuários, perfis, ativação/desativação e associação a BUs. |
