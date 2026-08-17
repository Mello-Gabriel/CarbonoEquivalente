# SDD-012 — Modelagem de Associações Usuário-BU e Usuário-LocalIndicator

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-012 |
| Título | Modelagem de Associações Usuário-BU e Usuário-Indicador Local |
| Versão | 2.1 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

> **Harmonização (ver [SDD-000 §7](./SDD-000-introducao.md)):** esta SDD é a **dona canônica** da associação **`user_local_indicator`** (preenchedor/validador por instância). O modelo alternativo `local_indicator_assignment` (uma linha por `assignment_type`) foi **descontinuado** e substituído por `user_local_indicator`. A tabela `user` e a tabela `user_business_unit` são **definidas na [SDD-011](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)**; aqui são apenas referenciadas.

## 1. Contexto e Motivação

### 1.1 Dor

O sistema de inventário de GEE envolve muitos atores: administradores globais, administradores locais, preenchedores e validadores. Sem associações explícitas:

- Não é possível saber quais usuários têm acesso a cada unidade de negócio (BU).
- Não há controle sobre quem deve preencher ou validar cada instância de indicador (`LocalIndicator`).
- Um mesmo usuário pode precisar de papéis diferentes em BUs distintas.

### 1.2 Solução

Padronizar duas associações:

- **`user_business_unit`** (definida na SDD-011): associação N:M entre usuário e BU, com papel local (`role_in_bu`). Usada para isolamento de dados por BU.
- **`user_local_indicator`** (definida nesta SDD): associação entre usuário e instância `LocalIndicator`, com as permissões `can_fill` (preenchedor) e `can_validate` (validador) e um flag `is_active`. É a base para a geração de tarefas (SDD-013).

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### UserBusinessUnit (referência — canônica na SDD-011)

- Associação N:M entre usuário e BU; unicidade (`user_id`, `business_unit_id`).
- `role_in_bu` define o papel local (ex.: `responsável`, `delegado`).
- Estrutura completa em [SDD-011 §3.6](./SDD-011-modelagem-usuarios-perfis-autenticacao.md).

#### UserLocalIndicator (canônica nesta SDD)

- Pertence obrigatoriamente a um `user` e a um `LocalIndicator`.
- `can_fill` e `can_validate` são flags 0/1; **pelo menos uma** deve ser 1.
- `is_active` (0/1, default 1) permite ativar/inativar a associação sem excluí-la.
- A combinação (`user_id`, `local_indicator_id`) é **única** — um único registro guarda ambas as permissões.
- O mesmo usuário pode ser preenchedor **e** validador da mesma instância (ambas as flags em 1). A regra "quem preenche não valida" é aplicada na **ação** de validação (SDD-110/SDD-118), não no cadastro.
- `created_by` registra quem criou a associação (FK `user.id`).
- `created_at`/`updated_at` são preenchidos pelo servidor.
- Não é permitido associar usuário inativo nem usuário sem acesso à BU do `LocalIndicator` (validação na API — SDD-117).
- A exclusão de um `LocalIndicator` ou de um `user` remove as associações em cascata; tarefas já geradas **não** são apagadas (SDD-013).

### 2.2 Integrações

- `user_business_unit` referencia `user` (SDD-011) e `business_unit` (SDD-002).
- `user_local_indicator` referencia `user` (SDD-011) e `local_indicator` (SDD-008), e alimenta a geração de tarefas (SDD-013), o lançamento/validação (SDD-110) e os dashboards (SDD-124).

## 3. Modelagem de Dados

### 3.1 Tabela `user_business_unit` (referência)

Definição canônica em [SDD-011 §3.6](./SDD-011-modelagem-usuarios-perfis-autenticacao.md). Resumo:

| Coluna | Tipo | Constraints | Descrição |
|--------|------|-------------|-----------|
| `id` | `Integer` | PK | Identificador. |
| `user_id` | `Integer` | FK → `user.id`, `CASCADE`; UK(`user_id`,`business_unit_id`) | Usuário. |
| `business_unit_id` | `Integer` | FK → `business_unit.id`, `RESTRICT`; UK(`user_id`,`business_unit_id`) | BU. |
| `role_in_bu` | `String` | nullable | Papel local. |
| `assigned_at` | `DateTime` | server default | Data do vínculo. |
| `assigned_by` | `Integer` | FK → `user.id`, `SET NULL` | Quem vinculou. |

### 3.2 Tabela `user_local_indicator` (canônica)

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `user_id` | `Integer` | Sim | FK → `user.id`, `CASCADE` | Usuário responsável. |
| `local_indicator_id` | `Integer` | Sim | FK → `local_indicator.id`, `CASCADE` | Instância do indicador. |
| `can_fill` | `Integer` | Não | default=0 | Pode preencher. |
| `can_validate` | `Integer` | Não | default=0 | Pode validar. |
| `is_active` | `Integer` | Não | default=1 | Vínculo ativo. |
| `created_by` | `Integer` | Não | FK → `user.id`, `SET NULL` | Quem criou a associação. |
| `notes` | `String` | Não | nullable | Observações administrativas. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Data de criação. |
| `updated_at` | `DateTime` | Sim | `server_default=func.now(), onupdate=func.now()` | Atualização. |

**Constraints adicionais:**
- `UniqueConstraint("user_id", "local_indicator_id")`.
- Check constraint: `can_fill = 1 OR can_validate = 1`.

**Relacionamentos:**
- `user` → `User` (N:1).
- `local_indicator` → `LocalIndicator` (N:1).
- `creator` → `User` (N:1, via `created_by`).
- `tasks` → `Task` (1:N, `RESTRICT`) — ver SDD-013.

### 3.3 Diagrama Conceitual

```text
+------+      +----------------------+      +---------------+
| User |<---->| user_business_unit   |<---->| BusinessUnit  |
+------+ N:M  +----------------------+      +---------------+
   |
   |          +----------------------+      +-------------+
   +--------->| user_local_indicator      |<---->| LocalIndicator  |
       1:N    | (can_fill/validate)  | N:1  +-------------+
              +----------------------+
                        |
                        v (1:N)
                     +-------+
                     | Task  |
                     +-------+
```

## 4. API / Interface

### 4.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /user-business-units` | Lista associações usuário-BU. Filtros: `user_id`, `business_unit_id`, `role_in_bu`. |
| `POST /user-business-units` | Cria associação usuário-BU. |
| `PUT /user-business-units/{user_id}/{business_unit_id}` | Atualiza o papel local. |
| `DELETE /user-business-units/{user_id}/{business_unit_id}` | Remove a associação. |
| `GET /user-local-indicators` | Lista associações usuário-`LocalIndicator`. Filtros: `user_id`, `local_indicator_id`, `can_fill`, `can_validate`, `is_active`. |
| `POST /user-local-indicators` | Cria associação usuário-`LocalIndicator`. |
| `PUT /user-local-indicators/{id}` | Atualiza permissões/status do vínculo. |
| `DELETE /user-local-indicators/{id}` | Remove o vínculo (tarefas existentes preservadas). |
| `GET /local-indicators/{id}/assignments` | Lista responsáveis (preenchedores/validadores) de um `LocalIndicator`. |

### 4.2 Schemas

- `UserBusinessUnitBase`: `user_id`, `business_unit_id`, `role_in_bu`.
- `UserLocalIndicatorBase`: `user_id`, `local_indicator_id`, `can_fill`, `can_validate`, `is_active`, `created_by`, `notes`.
- `UserLocalIndicatorResponse`: `id`, campos do base, `created_at`, `updated_at`.

## 5. Indicações de Testes

### 5.1 Integridade Referencial

- Excluir `user` com `user_business_unit` → cascata.
- Excluir `business_unit` com `user_business_unit` → cascata.
- Excluir `LocalIndicator` com `user_local_indicator` → cascata; tarefas históricas preservadas.
- Excluir `user` com `user_local_indicator` → cascata.

### 5.2 Unicidade e Validação

- Associação duplicada (`user_id`, `business_unit_id`) → erro.
- Associação duplicada (`user_id`, `local_indicator_id`) → erro.
- `can_fill = 0` e `can_validate = 0` → 422.
- Usuário inativo ou sem acesso à BU do indicador → 422 (regra aplicada na API).
- Mesmo usuário com ambas as flags ativas no mesmo `LocalIndicator` → permitido (registro único).

## 6. Critérios de Aceitação

- [ ] `user_business_unit` vincula usuários a BUs com papel local (definição na SDD-011).
- [ ] `user_local_indicator` vincula usuários a `LocalIndicator` com `can_fill`/`can_validate`/`is_active`.
- [ ] Um único registro guarda ambas as permissões do mesmo usuário no mesmo indicador.
- [ ] Cada `LocalIndicator` aceita múltiplos preenchedores e validadores.
- [ ] Associações duplicadas são rejeitadas.
- [ ] Exclusão de `user`/`LocalIndicator` limpa associações sem apagar tarefas históricas.

## 7. Dependências

- [SDD-000 — Introdução e Modelo Canônico](./SDD-000-introducao.md)
- [SDD-002 — Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-008 — Indicadores](./SDD-008-modelagem-indicadores.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md) (donas de `user` e `user_business_unit`)
- [SDD-013 — Tarefas](./SDD-013-modelagem-tarefas-preenchimento-validacao.md)

## 8. Decisões de Design

- **`user_local_indicator` único por (usuário, indicador):** simplifica a manutenção e evita ambiguidade; ambas as permissões cabem em uma linha.
- **`is_active` em vez de exclusão:** permite suspender um responsável preservando histórico e tarefas.
- **Segregação na ação:** permitir ambas as flags no mesmo registro dá flexibilidade organizacional; a regra "quem preenche não valida" é checada na execução.
- **`user` e `user_business_unit` na SDD-011:** evita duplicação de modelagem de identidade/acesso.
- **CASCADE nas associações:** tabelas associativas não devem impedir a exclusão das entidades que referenciam.

## 9. Exemplos

### 9.1 Associar usuário a uma BU

```http
POST /user-business-units
Content-Type: application/json

{ "user_id": 1, "business_unit_id": 10, "role_in_bu": "responsável" }
```

### 9.2 Associar preenchedor e validador

```http
POST /user-local-indicators
Content-Type: application/json

{ "user_id": 2, "local_indicator_id": 5, "can_fill": 1, "can_validate": 0, "created_by": 1 }
```

```http
POST /user-local-indicators
Content-Type: application/json

{ "user_id": 3, "local_indicator_id": 5, "can_fill": 0, "can_validate": 1, "created_by": 1 }
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Modelagem inicial de `user_business_unit` e `local_indicator_assignment`. |
| 2.0 | 2026-06-15 | Harmonização (SDD-000 §7): substituição de `local_indicator_assignment` pela associação canônica `user_local_indicator` (`can_fill`/`can_validate`/`is_active`/`created_by`); `user` e `user_business_unit` passam a ser referenciados da SDD-011 em vez de redefinidos. |
| 2.1 | 2026-06-16 | Renomeação para `local_indicator` (front "Indicador Local") e `global_indicator`; a associação canônica passa a se chamar `user_local_indicator`. |
