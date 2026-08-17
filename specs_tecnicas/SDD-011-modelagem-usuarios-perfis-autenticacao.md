# SDD-011 — Modelagem de Usuários, Perfis e Autenticação

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-011 |
| Título | Modelagem de Usuários, Perfis e Autenticação |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O sistema de inventário de GEE lida com dados operacionais sensíveis e auditáveis. Sem controle de acesso:

- Qualquer usuário pode criar, alterar ou excluir registros de emissão sem rastreabilidade.
- Não há separação entre quem lança dados, quem valida e quem administra configurações.
- Não é possível restringir o acesso por unidade de negócio (BU), expondo dados de toda a organização.
- Não há integração com o provedor de identidade corporativo (Microsoft Entra ID), forçando gestão manual de credenciais.

### 1.2 Solução

Criar um modelo de autenticação e autorização baseado em:

- **`user`**: identidade do usuário vinculada ao Microsoft Entra ID.
- **`role`**: perfil funcional (preenchedor, validador, admin local, admin geral, mantenedor, auditor).
- **`permission`**: permissão granular de ação no sistema.
- **`role_permission`**: associação de permissões a perfis.
- **`user_role`**: associação de perfis a usuários.
- **`user_business_unit`**: associação de usuários a BUs, com papel opcional por BU.

A autenticação é delegada ao Microsoft Entra ID via OpenID Connect. O sistema armazena apenas o identificador externo (`entra_id`), e-mail e nome.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### User

- `entra_id` é único global e imutável após a criação.
- `email` é obrigatório e único.
- `name` é obrigatório.
- `is_active` é um flag inteiro 0/1 (padrão 1).
- Não é possível excluir um usuário que possua registros de emissão ou resultados vinculados como criador/alterador.
- Usuários inativos (`is_active = 0`) não conseguem autenticar-se nem executar ações, mas permanecem no histórico.

#### Role

- `name` é único global.
- `description` é opcional.
- `is_system` indica se o perfil é gerenciado pelo sistema e não pode ser excluído.
- Os perfis padrão são:
  - `preenchedor`: lança e edita registros de consumo nas BUs autorizadas.
  - `validador`: revisa, aprova e rejeita registros de consumo.
  - `admin_local`: gerencia usuários, indicadores e configurações dentro das BUs atribuídas.
  - `admin_geral`: acesso irrestrito a configurações globais e a todas as BUs.
  - `mantenedor`: cadastra e atualiza tabelas de referência (fatores de emissão, conversões, gases).
  - `auditor`: acesso somente leitura a relatórios, registros e trilhas de auditoria.

#### Permission

- `code` é único global.
- `name` e `description` são obrigatórios.
- `resource` e `action` categorizam a permissão (ex.: `emission_record`, `create`).

#### RolePermission

- A combinação (`role_id`, `permission_id`) deve ser única.
- Perfis do sistema podem ter permissões fixas definidas em seed.

#### UserRole

- A combinação (`user_id`, `role_id`) deve ser única.
- Um usuário pode ter zero ou mais perfis.
- Um usuário sem perfis ativo não consegue acessar funcionalidades protegidas.

#### UserBusinessUnit

- A combinação (`user_id`, `business_unit_id`) deve ser única.
- Vincula um usuário a uma ou mais BUs para fins de isolamento de dados.
- `role_in_bu` é opcional e permite um papel específico na BU (ex.: "responsável", "delegado").
- Usuários com o perfil `admin_geral` não precisam estar vinculados a BUs para acessar qualquer unidade.
- Usuários com perfis operacionais só visualizam/editam dados das BUs associadas.

### 2.2 Fluxos de Autenticação e Autorização

#### Login via Microsoft Entra ID

1. O frontend redireciona o usuário para o Microsoft Entra ID.
2. Após autenticação bem-sucedida, o Entra ID retorna um token JWT contendo `oid`, `email` e `name`.
3. O backend valida o token e busca o usuário por `entra_id`.
4. Se o usuário não existir, ele é criado automaticamente (just-in-time provisioning) com `is_active = 1`, mas sem perfis.
5. Se o usuário estiver inativo, a autenticação é negada.
6. O backend emite um token de sessão contendo `user_id`, `roles` e `business_unit_ids`.

#### Verificação de Acesso a uma BU

1. A API recebe a requisição protegida.
2. Extrai `user_id` do token.
3. Se o usuário possuir o perfil `admin_geral`, permite o acesso.
4. Caso contrário, verifica se a BU solicitada está em `user_business_unit` do usuário.
5. Se não estiver, retorna 403.

#### Verificação de Permissão

1. A API identifica os `role_id` do usuário.
2. Busca as permissões associadas a esses perfis em `role_permission`.
3. Se a permissão necessária estiver presente, permite a ação.
4. Caso contrário, retorna 403.

### 2.3 Integrações

- `User` é referenciado por `UserRole`, `UserBusinessUnit` e futuramente por trilhas de auditoria.
- `BusinessUnit` é referenciado por `UserBusinessUnit`.
- `Role` é referenciado por `UserRole` e `RolePermission`.
- `Permission` é referenciado por `RolePermission`.

## 3. Modelagem de Dados

### 3.1 Tabela `user`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `entra_id` | `String` | Sim | `UNIQUE`, não nulo | Identificador do Microsoft Entra ID. |
| `email` | `String` | Sim | `UNIQUE`, não nulo | E-mail corporativo. |
| `name` | `String` | Sim | não nulo | Nome completo do usuário. |
| `is_active` | `Integer` | Não | default=1 | Flag de ativo. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Data de criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Data de atualização. |

**Relacionamentos:**
- `user_roles` → `UserRole` (1:N, `CASCADE`).
- `user_business_units` → `UserBusinessUnit` (1:N, `CASCADE`).

### 3.2 Tabela `role`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `name` | `String` | Sim | `UNIQUE`, não nulo | Nome do perfil. |
| `description` | `String` | Não | nullable | Descrição do perfil. |
| `is_system` | `Integer` | Não | default=0 | Indica perfil gerenciado pelo sistema. |

**Relacionamentos:**
- `user_roles` → `UserRole` (1:N, `RESTRICT`).
- `role_permissions` → `RolePermission` (1:N, `CASCADE`).

### 3.3 Tabela `permission`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `code` | `String` | Sim | `UNIQUE`, não nulo | Código canônico da permissão. |
| `name` | `String` | Sim | não nulo | Nome legível. |
| `description` | `String` | Não | nullable | Descrição. |
| `resource` | `String` | Sim | não nulo | Recurso protegido. |
| `action` | `String` | Sim | não nulo | Ação permitida. |

**Relacionamentos:**
- `role_permissions` → `RolePermission` (1:N, `RESTRICT`).

### 3.4 Tabela `role_permission`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `role_id` | `Integer` | Sim | FK → `role.id`, `CASCADE` | Perfil. |
| `permission_id` | `Integer` | Sim | FK → `permission.id`, `RESTRICT` | Permissão. |

**Constraints adicionais:**
- `UniqueConstraint("role_id", "permission_id")`.

**Relacionamentos:**
- `role` → `Role` (N:1).
- `permission` → `Permission` (N:1).

### 3.5 Tabela `user_role`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `user_id` | `Integer` | Sim | FK → `user.id`, `CASCADE` | Usuário. |
| `role_id` | `Integer` | Sim | FK → `role.id`, `RESTRICT` | Perfil. |
| `granted_at` | `DateTime` | Sim | `server_default=func.now()` | Data de concessão. |
| `granted_by` | `Integer` | Não | FK → `user.id`, `SET NULL` | Usuário que concedeu o perfil. |

**Constraints adicionais:**
- `UniqueConstraint("user_id", "role_id")`.

**Relacionamentos:**
- `user` → `User` (N:1).
- `role` → `Role` (N:1).
- `granted_by_user` → `User` (N:1).

### 3.6 Tabela `user_business_unit`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `user_id` | `Integer` | Sim | FK → `user.id`, `CASCADE` | Usuário. |
| `business_unit_id` | `Integer` | Sim | FK → `business_unit.id`, `RESTRICT` | Unidade de negócio. |
| `role_in_bu` | `String` | Não | nullable | Papel do usuário na BU. |
| `assigned_at` | `DateTime` | Sim | `server_default=func.now()` | Data de vínculo. |
| `assigned_by` | `Integer` | Não | FK → `user.id`, `SET NULL` | Usuário que realizou o vínculo. |

**Constraints adicionais:**
- `UniqueConstraint("user_id", "business_unit_id")`.

**Relacionamentos:**
- `user` → `User` (N:1).
- `business_unit` → `BusinessUnit` (N:1).
- `assigned_by_user` → `User` (N:1).

### 3.7 Diagrama Conceitual

```text
+-------+       +-----------+       +------------+
| User  |<----->| UserRole  |<----->| Role       |
+-------+       +-----------+       +------------+
   | 1:N                                  | 1:N
   |                                      v
   |                              +----------------+
   |                              | RolePermission |
   |                              +----------------+
   |                                      | N:1
   v                                      v
+----------------+                   +------------+
| UserBusiness   |                   | Permission |
| Unit           |                   +------------+
+----------------+
        |
        v
+-------------+
| BusinessUnit|
+-------------+
```

## 4. API / Interface

### 4.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `POST /auth/login` | Inicia o fluxo de login via Microsoft Entra ID. |
| `POST /auth/callback` | Recebe o token do Entra ID e cria/emite sessão. |
| `POST /auth/logout` | Invalida a sessão atual. |
| `GET /auth/me` | Retorna o usuário autenticado, perfis e BUs. |
| `GET /users` | Lista usuários com filtros por `email`, `name`, `is_active`. |
| `POST /users` | Cria usuário manualmente (admin). |
| `GET /users/{id}` | Detalha usuário, perfis e BUs. |
| `PUT /users/{id}` | Atualiza dados básicos e status. |
| `DELETE /users/{id}` | Inativa ou remove usuário. |
| `GET /roles` | Lista perfis. |
| `POST /roles` | Cria perfil customizado. |
| `PUT /roles/{id}` | Atualiza descrição. |
| `DELETE /roles/{id}` | Remove perfil não sistema. |
| `GET /permissions` | Lista permissões. |
| `POST /roles/{id}/permissions` | Associa permissões a um perfil. |
| `DELETE /roles/{id}/permissions/{permission_id}` | Remove associação. |
| `POST /users/{id}/roles` | Atribui perfis a um usuário. |
| `DELETE /users/{id}/roles/{role_id}` | Remove perfil do usuário. |
| `POST /users/{id}/business-units` | Vincula usuário a BUs. |
| `DELETE /users/{id}/business-units/{business_unit_id}` | Remove vínculo com BU. |

### 4.2 Schemas

- `UserBase`: `entra_id`, `email`, `name`, `is_active`.
- `RoleBase`: `name`, `description`, `is_system`.
- `PermissionBase`: `code`, `name`, `description`, `resource`, `action`.
- `UserRoleBase`: `user_id`, `role_id`.
- `UserBusinessUnitBase`: `user_id`, `business_unit_id`, `role_in_bu`.
- `AuthMeResponse`: `id`, `email`, `name`, `roles`, `business_units`.

## 5. Indicações de Testes

### 5.1 Autenticação

- Token válido do Entra ID com `entra_id` inexistente → cria usuário e retorna sessão.
- Token válido com usuário inativo → 403.
- Token inválido ou expirado → 401.
- Callback sem token → 400.

### 5.2 Autorização por Perfil

- Usuário com `preenchedor` consegue criar `EmissionRecord`.
- Usuário com `preenchedor` não consegue aprovar registros.
- Usuário com `validador` consegue aprovar/rejeitar registros.
- Usuário com `auditor` consegue listar registros mas não editá-los.
- Usuário com `admin_geral` acessa qualquer BU.
- Usuário sem perfil ativo → 403 em endpoints protegidos.

### 5.3 Autorização por BU

- Usuário vinculado à BU 1 acessa dados da BU 1.
- Usuário não vinculado à BU 2 recebe 403 ao acessar dados da BU 2.
- Usuário com `admin_geral` acessa BU 2 sem vínculo explícito.

### 5.4 Integridade Referencial

- Excluir `role` com `UserRole` vinculado → 409.
- Excluir `permission` com `RolePermission` vinculado → 409.
- Excluir `business_unit` com `UserBusinessUnit` vinculado → 409.
- Excluir `user` remove `UserRole` e `UserBusinessUnit` em cascata.

### 5.5 Unicidade

- `entra_id` duplicado → erro.
- `email` duplicado → erro.
- `role.name` duplicado → erro.
- `permission.code` duplicado → erro.
- (`user_id`, `role_id`) duplicado → erro.
- (`user_id`, `business_unit_id`) duplicado → erro.
- (`role_id`, `permission_id`) duplicado → erro.

## 6. Critérios de Aceitação

- [ ] Tabelas `user`, `role`, `permission`, `role_permission`, `user_role` e `user_business_unit` criadas.
- [ ] Autenticação via Microsoft Entra ID funciona com criação automática de usuário.
- [ ] Perfis padrão (`preenchedor`, `validador`, `admin_local`, `admin_geral`, `mantenedor`, `auditor`) existem como seed.
- [ ] Permissões granulares podem ser associadas a perfis customizados.
- [ ] Acesso por BU é restrito aos usuários vinculados, exceto `admin_geral`.
- [ ] Usuários inativos não conseguem autenticar-se.
- [ ] A API protege endpoints sensíveis exigindo autenticação e permissões.
- [ ] Histórico de concessão de perfis e vínculos de BU é auditável.

## 7. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md).
- [SDD-002 — Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md).
- [SDD-009 — Registros de Consumo e Resultados de Emissão](./SDD-009-modelagem-registros-resultados.md) (para restrições de acesso a registros).

## 8. Decisões de Design

- **Autenticação delegada ao Entra ID:** o sistema não armazena senhas nem gerencia credenciais, reduzindo riscos de segurança.
- **Just-in-time provisioning:** usuários são criados automaticamente no primeiro login, mas precisam receber perfis manualmente.
- **RBAC + ABAC:** perfis agrupam permissões (RBAC) e o vínculo a BU adiciona controle de acesso baseado em atributo (ABAC).
- **`admin_geral` como bypass de BU:** simplifica a gestão centralizada, mas deve ser concedido com restrição.
- **Flags como inteiros:** `is_active` e `is_system` são `Integer` (0/1) para alinhamento com o restante do modelo. Recomenda-se migração futura para `Boolean`.
- **Soft delete não aplicado:** exclusões são físicas, salvo quando impedidas por FK. Usuários devem ser inativados em vez de excluídos.
- **Tabela `permission` explícita:** permite evoluir para permissões dinâmicas e interfaces de configuração sem alterar código.

## 9. Exemplos

### 9.1 Payload de criação de usuário manual

```http
POST /users
Content-Type: application/json

{
  "entra_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "joao.silva@empresa.com",
  "name": "João Silva",
  "is_active": 1
}
```

### 9.2 Atribuição de perfis a um usuário

```http
POST /users/42/roles
Content-Type: application/json

{
  "role_id": 3
}
```

### 9.3 Vínculo de usuário a BUs

```http
POST /users/42/business-units
Content-Type: application/json

{
  "business_unit_id": 5,
  "role_in_bu": "responsável"
}
```

### 9.4 Resposta do endpoint `/auth/me`

```json
{
  "id": 42,
  "email": "joao.silva@empresa.com",
  "name": "João Silva",
  "roles": [
    { "id": 3, "name": "preenchedor" },
    { "id": 4, "name": "admin_local" }
  ],
  "business_units": [
    { "id": 5, "name": "Fábrica Norte", "role_in_bu": "responsável" },
    { "id": 7, "name": "Fábrica Sul", "role_in_bu": "delegado" }
  ]
}
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Modelagem inicial de usuários, perfis, permissões e autenticação via Microsoft Entra ID. |
