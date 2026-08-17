# SDD-115 — RF: Autenticação e Login (Microsoft Entra ID)

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-115 |
| Título | RF: Autenticação e Login (Microsoft Entra ID) |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O sistema de inventário de GEE armazena dados operacionais, fatores de emissão e registros auditáveis. Sem um fluxo de autenticação integrado:

- Qualquer requisição à API é tratada como anônima, impossibilitando rastrear quem criou ou alterou cada registro.
- Não há como garantir que apenas colaboradores da organização acessem o sistema.
- A gestão manual de senhas aumenta o risco de segurança e sobrecarga operacional.
- O frontend não consegue identificar o usuário logado nem adaptar menus e permissões dinamicamente.

### 1.2 Solução

Implementar autenticação delegada ao **Microsoft Entra ID** via OpenID Connect, com os seguintes elementos:

- **Login via Entra ID:** o usuário é redirecionado para o provedor de identidade corporativo.
- **Callback OAuth2:** o backend recebe o código de autorização, obtém tokens e identifica o usuário.
- **Token JWT de sessão:** após validação, o backend emite um JWT contendo identidade, perfis e unidades de negócio autorizadas.
- **Mapeamento de usuário:** usuários do Entra ID são vinculados automaticamente a registros da tabela `user` (just-in-time provisioning).
- **Logout:** encerra a sessão no cliente e invalida o token no backend.
- **Proteção de rotas:** todos os endpoints sensíveis exigem autenticação e, quando aplicável, permissões ou vínculo a BU.

## 2. Comportamento Esperado

### 2.1 Funcionalidades

#### 2.1.1 Iniciar login

- O frontend solicita ao backend o URL de autenticação do Entra ID.
- O backend retorna a URL de autorização contendo `client_id`, `redirect_uri`, `response_type=code`, `scope` (openid, profile, email) e `state`.
- O frontend redireciona o navegador para essa URL.
- O `state` deve ser armazenado temporariamente para validação no callback.

#### 2.1.2 Callback e emissão de sessão

- Após autenticação no Entra ID, o navegador é redirecionado para `POST /auth/callback` com o código de autorização e o `state`.
- O backend valida o `state` e troca o código por tokens no Entra ID.
- O backend valida o `id_token` (assinatura, emissor, audience, expiração).
- O backend extrai `oid`, `email` e `name` das claims do token.
- O backend busca o usuário por `entra_id`.
  - Se não existir, cria o usuário automaticamente com `is_active = 1` e sem perfis.
  - Se existir e estiver inativo (`is_active = 0`), a autenticação é negada.
- O backend emite um JWT de sessão contendo `user_id`, `email`, `roles` e `business_unit_ids`.
- O token de sessão é retornado ao frontend, que o armazena de forma segura (httpOnly cookie ou storage protegido).

#### 2.1.3 Sessão autenticada

- O frontend inclui o token de sessão em todas as requisições à API.
- O backend valida o token em cada requisição protegida.
- O endpoint `GET /auth/me` retorna os dados do usuário autenticado, perfis e BUs vinculadas.

#### 2.1.4 Logout

- O frontend invoca `POST /auth/logout`.
- O backend adiciona o token à uma lista de invalidação (ou remove o cookie de sessão).
- O frontend remove o token do cliente e redireciona para a tela de login.

### 2.2 Regras de Negócio

- Apenas usuários com `is_active = 1` conseguem autenticar-se.
- Usuários criados automaticamente não possuem perfis nem acesso a BUs até que um administrador os configure.
- O token de sessão possui tempo de expiração curto (ex.: 15 minutos a 2 horas) e deve ser renovado mediante refresh token quando aplicável.
- O `entra_id` extraído do token é imutável e serve como chave de ligação com a tabela `user`.
- O `email` retornado pelo Entra ID deve ser validado contra o domínio corporativo quando configurado.

### 2.3 Fluxos Principais

#### Fluxo de login

```text
1. Usuário clica em "Entrar com Microsoft" no frontend.
2. Frontend chama GET /auth/login-url.
3. Backend retorna URL de autorização do Entra ID + state.
4. Frontend redireciona o navegador para o Entra ID.
5. Usuário autentica-se no Entra ID.
6. Entra ID redireciona para /auth/callback?code=...&state=...
7. Backend valida state e troca code por id_token.
8. Backend localiza ou cria usuário por entra_id.
9. Backend emite JWT de sessão.
10. Frontend armazena token e redireciona para o dashboard.
```

#### Fluxo de requisição protegida

```text
1. Frontend envia requisição com Authorization: Bearer <token>.
2. Backend valida assinatura e expiração do JWT.
3. Backend extrai user_id, roles e business_unit_ids.
4. Backend aplica regras de autorização (RBAC/ABAC).
5. Backend executa a operação ou retorna 403.
```

### 2.4 Fluxos Alternativos e de Erro

- **Callback sem code ou state:** retorna 400 com mensagem clara.
- **State inválido ou expirado:** retorna 401.
- **Token do Entra ID inválido ou expirado:** retorna 401.
- **Usuário inativo:** retorna 403 informando que o acesso foi suspenso.
- **Domínio de e-mail não permitido:** retorna 403.
- **Falha na comunicação com o Entra ID:** retorna 502 com log interno.
- **Token de sessão ausente:** retorna 401.
- **Token de sessão expirado:** retorna 401 com indicativo para renovação.
- **Token na lista de invalidação:** retorna 401.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/auth/login-url` | `GET` | Retorna URL de autorização do Entra ID e `state`. |
| `/auth/callback` | `POST` | Recebe code e state, valida no Entra ID e emite JWT de sessão. |
| `/auth/me` | `GET` | Retorna usuário autenticado, perfis e BUs. |
| `/auth/logout` | `POST` | Invalida a sessão atual. |
| `/auth/refresh` | `POST` | Emite novo JWT de sessão a partir de refresh token válido (quando aplicável). |

### 3.2 Schemas

#### LoginUrlResponse

```json
{
  "authorization_url": "https://login.microsoftonline.com/{tenant}/oauth2/v2.0/authorize?...",
  "state": "abc123..."
}
```

#### AuthCallbackRequest

```json
{
  "code": "0.ABC...",
  "state": "abc123..."
}
```

#### AuthTokenResponse

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "bearer",
  "expires_in": 3600,
  "refresh_token": "eyJ..."
}
```

#### AuthMeResponse

```json
{
  "id": 42,
  "entra_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "joao.silva@empresa.com",
  "name": "João Silva",
  "is_active": 1,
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

### 3.3 Telas

- **Tela de login:** botão "Entrar com Microsoft" e redirecionamento para o Entra ID.
- **Tela de callback/processamento:** exibe indicador de carregamento enquanto o backend valida o login.
- **Tela de acesso negado:** exibida quando o usuário está inativo, com domínio não permitido ou sem perfis.
- **Menu e layout autenticado:** exibe nome, e-mail e opções de logout; oculta/itens conforme perfis e permissões.

## 4. Indicações de Testes

### 4.1 Autenticação

- Login bem-sucedido cria usuário inexistente e retorna JWT válido.
- Login com usuário já existente retorna JWT contendo perfis e BUs atualizadas.
- Login com usuário inativo retorna 403.
- Callback com state inválido retorna 401.
- Callback com code inválido retorna 401.
- Callback sem code ou state retorna 400.
- E-mail fora do domínio corporativo retorna 403 (quando configurado).

### 4.2 Sessão e Token

- Requisição sem token retorna 401.
- Requisição com token expirado retorna 401.
- Requisição com token assinado incorretamente retorna 401.
- Requisição com token na lista de invalidação retorna 401.
- Refresh token válido emite novo access token.
- Refresh token expirado ou reutilizado retorna 401.

### 4.3 Proteção de Rotas

- Endpoint público (`/auth/login-url`) acessível sem autenticação.
- Endpoint protegido (`GET /auth/me`) acessível apenas com token válido.
- Endpoint que exige permissão específica retorna 403 para usuário sem a permissão.
- Endpoint que exige vínculo à BU retorna 403 para usuário sem acesso à BU solicitada.
- Usuário com perfil `admin_geral` acessa qualquer BU sem vínculo explícito.

### 4.4 Logout

- Logout adiciona token à lista de invalidação.
- Requisição subsequente com o mesmo token retorna 401.
- Logout sem token não gera erro.

## 5. Critérios de Aceitação

- [ ] Endpoint `/auth/login-url` retorna URL e state válidos do Entra ID.
- [ ] Endpoint `/auth/callback` valida state, troca code por token e cria/mapeia usuário corretamente.
- [ ] JWT de sessão contém `user_id`, `email`, `roles` e `business_unit_ids`.
- [ ] Usuários inativos não conseguem autenticar-se.
- [ ] Usuários novos são criados automaticamente sem perfis e sem BUs.
- [ ] Endpoint `/auth/me` retorna dados do usuário autenticado.
- [ ] Endpoint `/auth/logout` invalida a sessão.
- [ ] Todas as rotas administrativas e operacionais exigem autenticação.
- [ ] Rotas sensíveis exigem permissão ou vínculo à BU conforme a regra de negócio.
- [ ] Frontend redireciona para login quando recebe 401 e adapta interface conforme perfis.

## 6. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md)
- [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-012 — Modelagem de Associações Usuário-BU e Usuário-LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)
- [SDD-002 — Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)

## 7. Decisões de Design

- **Autenticação delegada ao Entra ID:** elimina gestão de senhas locais e aproveita MFA e políticas corporativas.
- **Just-in-time provisioning:** o primeiro login cria o usuário automaticamente, reduzindo onboarding manual, mas exige atribuição posterior de perfis e BUs.
- **JWT como token de sessão:** stateless e fácil de validar em cada requisição; requer controle de invalidação para logout.
- **Refresh token:** opcional na primeira versão; se implementado, deve ser rotativo e armazenado de forma segura.
- **HttpOnly cookie vs. Bearer token:** a escolha fica a critério da implementação frontend, desde que o token não seja exposto a XSS desnecessariamente.
- **Lista de invalidação:** pode ser implementada em cache (Redis) ou em banco; essencial para logout efetivo em arquitetura stateless.
- **Domínio de e-mail restrito:** configuração opcional por variável de ambiente para reforçar que apenas contas corporativas façam login.

## 8. Exemplos

### 8.1 Obter URL de login

```http
GET /auth/login-url
```

Resposta:

```json
{
  "authorization_url": "https://login.microsoftonline.com/tenant-id/oauth2/v2.0/authorize?client_id=...&response_type=code&redirect_uri=...&scope=openid%20profile%20email&state=abc123",
  "state": "abc123"
}
```

### 8.2 Callback após autenticação no Entra ID

```http
POST /auth/callback
Content-Type: application/json

{
  "code": "0.ABC...",
  "state": "abc123"
}
```

Resposta:

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "bearer",
  "expires_in": 3600,
  "refresh_token": "eyJ..."
}
```

### 8.3 Requisição protegida

```http
GET /auth/me
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

Resposta:

```json
{
  "id": 42,
  "entra_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "email": "joao.silva@empresa.com",
  "name": "João Silva",
  "is_active": 1,
  "roles": [
    { "id": 3, "name": "preenchedor" },
    { "id": 4, "name": "admin_local" }
  ],
  "business_units": [
    { "id": 5, "name": "Fábrica Norte", "role_in_bu": "responsável" }
  ]
}
```

### 8.4 Logout

```http
POST /auth/logout
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

Resposta:

```json
{
  "message": "Logout realizado com sucesso."
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial de autenticação e login via Microsoft Entra ID. |
