# SDD-117 — RF: Associação de Usuários a Unidades e Indicadores

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-117 |
| Título | RF: Associação de Usuários a Unidades e Indicadores |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O inventário de GEE é operado por diferentes atores em unidades de negócio distintas. Sem uma forma centralizada de associar usuários a BUs e indicadores:

- Não fica claro quem tem permissão para visualizar, preencher ou validar dados de cada unidade.
- Gestores desperdiçam tempo levantando manualmente os responsáveis por cada indicador.
- Usuários podem acessar indicadores de BUs às quais não deveriam ter acesso.
- Não é possível distribuir tarefas de preenchimento e validação de forma automática e auditável.
- A substituição de um responsável exige alterações pontuais em planilhas ou configurações espalhadas.

### 1.2 Solução

Disponibilizar funcionalidades para:

- Associar usuários a unidades de negócio (`BusinessUnit`) com um papel local (`role_in_bu`).
- Associar usuários a instâncias operacionais de indicadores (`LocalIndicator`) como preenchedor e/ou validador.
- Permitir múltiplos usuários por indicador e múltiplos indicadores por usuário.
- Refletir essas associações em telas de configuração, filtros de dados e geração de tarefas.

## 2. Comportamento Esperado

### 2.1 Funcionalidades

#### Associação de usuários a BUs

- Listar usuários e BUs disponíveis para associação.
- Vincular um usuário a uma ou mais BUs.
- Definir um papel local (`role_in_bu`) para cada vínculo (ex.: `admin`, `viewer`, `responsável`, `delegado`).
- Editar o papel de um vínculo existente.
- Remover um vínculo usuário-BU.

#### Associação de usuários a LocalIndicator

- Listar usuários e instâncias `LocalIndicator` disponíveis.
- Vincular um usuário a um `LocalIndicator` como:
  - **preenchedor** (`can_fill = 1`): responsável por lançar registros de consumo.
  - **validador** (`can_validate = 1`): responsável por revisar, aprovar ou rejeitar registros.
- Permitir que o mesmo usuário seja preenchedor e validador do mesmo `LocalIndicator`.
- Permitir que um `LocalIndicator` tenha múltiplos preenchedores e múltiplos validadores.
- Editar os papéis de preenchimento/validação de um vínculo existente.
- Remover um vínculo usuário-`LocalIndicator`.

#### Reflexo no sistema

- As associações usuário-BU devem ser usadas para filtrar dados e restringir acesso.
- As associações usuário-`LocalIndicator` devem alimentar a geração automática de tarefas de preenchimento e validação.
- A remoção de uma associação deve impedir a criação de novas tarefas futuras, sem apagar tarefas já existentes.

### 2.2 Regras de Negócio

- Um usuário pode estar associado a várias BUs.
- Uma BU pode ter vários usuários associados.
- A combinação (`user_id`, `business_unit_id`) deve ser única.
- O papel local na BU (`role_in_bu`) é obrigatório no vínculo.
- Um usuário pode estar associado a vários `LocalIndicator`.
- Um `LocalIndicator` pode ter vários usuários associados.
- A combinação (`user_id`, `local_indicator_id`) deve ser única.
- Pelo menos uma das flags `can_fill` ou `can_validate` deve ser verdadeira para o vínculo usuário-`LocalIndicator`.
- Não é permitido criar um vínculo usuário-`LocalIndicator` para um usuário que não tenha acesso à BU do indicador.
- Usuários inativos (`is_active = 0`) não podem ser associados a novas BUs nem a novos indicadores.
- Vínculos existentes de usuários inativos devem ser exibidos como inativos, mas não geram novas tarefas.

### 2.3 Fluxos Principais

#### Fluxo 1 — Associar usuário a uma BU

1. O administrador acessa a tela de associação usuário-BU.
2. Seleciona um usuário e uma BU.
3. Informa o papel local (`role_in_bu`).
4. O sistema valida a unicidade do vínculo.
5. O sistema persiste a associação e exibe mensagem de sucesso.

#### Fluxo 2 — Associar preenchedor a um LocalIndicator

1. O administrador acessa a tela de associação usuário-indicador.
2. Seleciona um usuário e um `LocalIndicator`.
3. Marca a opção "Pode preencher".
4. O sistema verifica se o usuário tem acesso à BU do `LocalIndicator`.
5. O sistema persiste a associação e exibe mensagem de sucesso.

#### Fluxo 3 — Associar validador a um LocalIndicator

1. O administrador acessa a tela de associação usuário-indicador.
2. Seleciona um usuário e um `LocalIndicator`.
3. Marca a opção "Pode validar".
4. O sistema verifica se o usuário tem acesso à BU do `LocalIndicator`.
5. O sistema persiste a associação e exibe mensagem de sucesso.

### 2.4 Fluxos Alternativos

- O usuário já possui vínculo com a BU: o sistema permite apenas alterar o papel local.
- O usuário já possui vínculo com o `LocalIndicator`: o sistema permite alterar as flags `can_fill` e/ou `can_validate`.
- O usuário perde acesso à BU: o sistema mantém os vínculos usuário-`LocalIndicator` existentes, mas bloqueia a criação de novos vínculos até que o acesso seja restabelecido.

### 2.5 Fluxos de Erro

- Tentar duplicar um vínculo usuário-BU → erro 409 com mensagem informando que o vínculo já existe.
- Tentar duplicar um vínculo usuário-`LocalIndicator` → erro 409.
- Tentar criar vínculo usuário-`LocalIndicator` sem acesso do usuário à BU → erro 422 com mensagem explicativa.
- Tentar criar vínculo usuário-`LocalIndicator` com `can_fill = 0` e `can_validate = 0` → erro 422.
- Tentar associar usuário inativo → erro 422.
- BU ou `LocalIndicator` inexistente → erro 404.

## 3. API / Interface

### 3.1 Endpoints

#### Associações usuário-BU

| Endpoint | Descrição |
|----------|-----------|
| `GET /user-business-units` | Lista associações usuário-BU. Filtros: `user_id`, `business_unit_id`, `role_in_bu`. |
| `POST /user-business-units` | Cria associação usuário-BU. |
| `PUT /user-business-units/{user_id}/{business_unit_id}` | Atualiza o papel local do vínculo. |
| `DELETE /user-business-units/{user_id}/{business_unit_id}` | Remove o vínculo usuário-BU. |

#### Associações usuário-LocalIndicator

| Endpoint | Descrição |
|----------|-----------|
| `GET /user-local-indicators` | Lista associações usuário-`LocalIndicator`. Filtros: `user_id`, `local_indicator_id`, `can_fill`, `can_validate`. |
| `POST /user-local-indicators` | Cria associação usuário-`LocalIndicator`. |
| `PUT /user-local-indicators/{id}` | Atualiza as permissões do vínculo. |
| `DELETE /user-local-indicators/{id}` | Remove o vínculo usuário-`LocalIndicator`. |

### 3.2 Telas

- **Configuração > Usuários e Acessos > Associação a Unidades:** grade com usuário, BU, papel local, ações de editar/remover.
- **Configuração > Usuários e Acessos > Associação a Indicadores:** grade com usuário, indicador, BU do indicador, flags de preenchimento/validação, ações de editar/remover.
- **Detalhe do usuário:** abas ou seções mostrando BUs e indicadores associados.
- **Detalhe do LocalIndicator:** seção listando preenchedores e validadores associados.

### 3.3 Schemas

- `UserBusinessUnitCreate`: `user_id`, `business_unit_id`, `role_in_bu`.
- `UserBusinessUnitUpdate`: `role_in_bu`.
- `UserBusinessUnitResponse`: `user_id`, `business_unit_id`, `role_in_bu`, `created_at`, `user` (resumo), `business_unit` (resumo).
- `UserLocalIndicatorCreate`: `user_id`, `local_indicator_id`, `can_fill`, `can_validate`.
- `UserLocalIndicatorUpdate`: `can_fill`, `can_validate`.
- `UserLocalIndicatorResponse`: `id`, `user_id`, `local_indicator_id`, `can_fill`, `can_validate`, `is_active`, `created_at`, `user` (resumo), `local_indicator` (resumo).

## 4. Indicações de Testes

### 4.1 Associação usuário-BU

- Criar vínculo válido → retorna 201.
- Criar vínculo duplicado → retorna 409.
- Criar vínculo para usuário inativo → retorna 422.
- Criar vínculo para BU inexistente → retorna 404.
- Atualizar papel local → valor persistido.
- Remover vínculo existente → retorna 204.
- Remover vínculo inexistente → retorna 404.

### 4.2 Associação usuário-LocalIndicator

- Criar vínculo como preenchedor → retorna 201 e `can_fill = 1`.
- Criar vínculo como validador → retorna 201 e `can_validate = 1`.
- Criar vínculo com ambos os papéis → retorna 201.
- Criar vínculo duplicado → retorna 409.
- Criar vínculo sem `can_fill` e sem `can_validate` → retorna 422.
- Criar vínculo para usuário sem acesso à BU do indicador → retorna 422.
- Criar vínculo para `LocalIndicator` inexistente → retorna 404.
- Atualizar papéis do vínculo → valores persistidos.
- Remover vínculo existente → retorna 204.

### 4.3 Múltiplos usuários por indicador

- Associar três preenchedores ao mesmo `LocalIndicator` → todos persistidos.
- Associar dois validadores ao mesmo `LocalIndicator` → todos persistidos.
- Associar o mesmo usuário como preenchedor e validador do mesmo `LocalIndicator` → permitido via único registro com ambas as flags ativas.

### 4.4 Integração com tarefas

- Geração de tarefas para um período cria tarefas apenas para associações ativas.
- Remover uma associação usuário-`LocalIndicator` não apaga tarefas já geradas.
- Usuário inativo não recebe novas tarefas em gerações futuras.

## 5. Critérios de Aceitação

- [ ] Interface permite associar usuários a BUs com papel local obrigatório.
- [ ] Interface permite associar usuários a `LocalIndicator` como preenchedor e/ou validador.
- [ ] Um `LocalIndicator` aceita múltiplos preenchedores e múltiplos validadores.
- [ ] Vínculos duplicados usuário-BU e usuário-`LocalIndicator` são rejeitados.
- [ ] Vínculo usuário-`LocalIndicator` exige acesso do usuário à BU do indicador.
- [ ] Vínculo usuário-`LocalIndicator` exige pelo menos uma permissão ativa (`can_fill` ou `can_validate`).
- [ ] Usuários inativos não podem ser associados a novas BUs ou indicadores.
- [ ] Associações são refletidas em filtros de dados e geração de tarefas.
- [ ] Remoção de associação não exclui tarefas históricas.

## 6. Dependências

- [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-012 — Modelagem de Associações Usuário-BU e Usuário-LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)
- [SDD-013 — Modelagem de Tarefas de Preenchimento e Validação](./SDD-013-modelagem-tarefas-preenchimento-validacao.md)
- [SDD-002 — Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-008 — Indicadores](./SDD-008-modelagem-indicadores.md)

## 7. Decisões de Design

- **Papel local por BU:** permite que um usuário tenha responsabilidades diferentes em cada unidade de negócio, sem depender exclusivamente de perfis globais.
- **Flags explícitas de preenchimento e validação:** torna clara a separação de responsabilidades e facilita a geração automática de tarefas.
- **Múltiplos usuários por indicador:** reconhece que equipes podem compartilhar a responsabilidade por um mesmo indicador.
- **Vínculo único por usuário e indicador:** um único registro `user_local_indicator` armazena ambas as permissões, simplificando a manutenção e evitando duplicidade.
- **Validação de acesso à BU no vínculo usuário-indicador:** reduz o risco de concessão indevida de responsabilidades em BUs fora do alcance do usuário.
- **Não exclusão em cascata de tarefas:** preserva o histórico de responsabilidades mesmo após a remoção de uma associação.

## 8. Exemplos

### 8.1 Associar usuário a uma BU

```http
POST /user-business-units
Content-Type: application/json

{
  "user_id": 42,
  "business_unit_id": 5,
  "role_in_bu": "responsável"
}
```

### 8.2 Associar preenchedor a um LocalIndicator

```http
POST /user-local-indicators
Content-Type: application/json

{
  "user_id": 42,
  "local_indicator_id": 18,
  "can_fill": 1,
  "can_validate": 0
}
```

### 8.3 Associar validador ao mesmo LocalIndicator

```http
POST /user-local-indicators
Content-Type: application/json

{
  "user_id": 43,
  "local_indicator_id": 18,
  "can_fill": 0,
  "can_validate": 1
}
```

### 8.4 Resposta de listagem de associações a um LocalIndicator

```json
[
  {
    "id": 101,
    "user_id": 42,
    "local_indicator_id": 18,
    "can_fill": 1,
    "can_validate": 0,
    "is_active": 1,
    "user": {
      "id": 42,
      "name": "João Silva",
      "email": "joao.silva@empresa.com"
    },
    "local_indicator": {
      "id": 18,
      "name": "Consumo de diesel - Fábrica Norte"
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
    },
    "local_indicator": {
      "id": 18,
      "name": "Consumo de diesel - Fábrica Norte"
    }
  }
]
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial da associação de usuários a unidades de negócio e indicadores. |
