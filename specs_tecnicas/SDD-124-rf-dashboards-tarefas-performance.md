# SDD-124 — RF: Dashboards de Tarefas e Performance

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-124 |
| Título | RF: Dashboards de Tarefas e Performance |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O fechamento do inventário de GEE depende de muitos preenchedores e validadores trabalhando em paralelo sobre centenas de indicadores. Sem visibilidade centralizada:

- Cada usuário não sabe quais tarefas são suas nem o prazo de cada uma.
- Administradores locais não conseguem acompanhar o progresso das unidades de negócio sob sua responsabilidade.
- A direção não tem visão consolidada do andamento geral do inventário nem dos gargalos.
- Não há indicadores de performance de emissões (totais por escopo, evolução mensal, comparativo entre unidades) para apoiar decisões.

### 1.2 Solução

Disponibilizar três dashboards contextuais, que se adaptam ao perfil do usuário autenticado, mais uma seção de performance de emissões:

- **Dashboard do usuário local ("Minhas Tarefas")**: foco operacional nas tarefas de preenchimento e validação atribuídas ao próprio usuário.
- **Dashboard do admin local ("Minhas Unidades")**: visão das BUs atribuídas ao administrador, com progresso de tarefas, usuários responsáveis e pendências.
- **Dashboard do admin geral ("Todas as Unidades")**: visão global de todas as BUs, períodos e performance do inventário.
- **Performance de Emissões**: gráficos e métricas sobre total de emissões, evolução temporal, distribuição por escopo/categoria e comparativo entre unidades.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

#### Autenticação e Perfis

- Os dashboards usam o usuário autenticado obtido via `/auth/me` (conforme [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)).
- O perfil define quais dashboards e dados são acessíveis:
  - `preenchedor` / `validador`: acessa apenas "Minhas Tarefas".
  - `admin_local`: acessa "Minhas Tarefas" e "Minhas Unidades".
  - `admin_geral`: acessa todos os dashboards, incluindo "Todas as Unidades" e "Performance de Emissões".
- Usuários sem perfil adequado recebem 403 ao tentar acessar dashboards não autorizados.

#### Dashboard do Usuário Local ("Minhas Tarefas")

- Lista tarefas do tipo `fill` e `validate` vinculadas ao `user_id` do usuário autenticado.
- Filtros padrão: `status`, `type`, `reporting_period_id`.
- Contadores principais:
  - Pendentes / Em andamento / Concluídas / Canceladas.
  - Atrasadas (período de reporte encerrado e status diferente de `completed`).
- Lista ordenada por prioridade: atrasadas primeiro, depois por `end_date` do período e status.
- Permite ações rápidas: iniciar (`start`), concluir (`complete`) e abrir o lançamento/validação associado.

#### Dashboard do Admin Local ("Minhas Unidades")

- Exibe apenas as BUs vinculadas ao usuário via `user_business_unit`.
- Para cada BU, apresenta:
  - Total de tarefas no período selecionado.
  - Distribuição por status.
  - Usuários responsáveis e suas respectivas cargas de trabalho.
  - Indicadores pendentes de preenchimento ou validação.
- Filtros: `business_unit_id`, `reporting_period_id`, `type`, `status`, `user_id`.
- Não permite ao admin local visualizar BUs fora do seu escopo.

#### Dashboard do Admin Geral ("Todas as Unidades")

- Exibe todas as BUs cadastradas, independentemente de vínculo.
- Visão consolidada por BU e por período.
- Contadores globais:
  - Total de tarefas criadas, concluídas, pendentes e atrasadas.
  - Períodos abertos e fechados.
  - Usuários ativos e inativos.
- Permite drill-down até o nível de tarefa individual.

#### Performance de Emissões

- Disponível para `admin_local` (limitado às suas BUs) e `admin_geral` (todas as BUs).
- Métricas principais:
  - Total de emissões (tCO₂e) no período selecionado.
  - Evolução mensal/trimestral/anual de emissões.
  - Distribuição por escopo (1, 2, 3) e categoria.
  - Comparativo entre unidades de negócio.
  - Top indicadores com maior contribuição.
- Filtros: `business_unit_id`, `scope_id`, `category_id`, `reporting_period_id` (ano/mês), `local_indicator_id`.
- Os valores são calculados a partir dos `EmissionResult` associados aos registros validados.

### 2.2 Fluxos Principais

#### Acesso ao Dashboard

1. Usuário acessa a rota `/dashboard` no frontend.
2. O frontend consulta `/auth/me` para identificar perfis e BUs.
3. O frontend redireciona para o dashboard padrão conforme o perfil:
   - `preenchedor` / `validador` → "Minhas Tarefas".
   - `admin_local` → "Minhas Unidades".
   - `admin_geral` → "Todas as Unidades".
4. O usuário pode alternar entre os dashboards aos quais tem acesso via menu lateral.

#### Carga de Dados do Dashboard

1. O frontend chama o endpoint apropriado (`/dashboard/my-tasks`, `/dashboard/my-units`, `/dashboard/all-units`, `/dashboard/emission-performance`).
2. A API aplica os filtros e restrições de acesso do usuário.
3. A API retorna agregações pré-calculadas e listas paginadas de registros.
4. O frontend renderiza cards, gráficos e tabelas.

### 2.3 Fluxos Alternativos

#### Período não Selecionado

- Se nenhum `reporting_period_id` for informado, o dashboard usa o período atual (ano/mês corrente) ou o último período aberto.

#### Sem Tarefas ou Emissões

- O dashboard exibe estado vazio com mensagem orientando o usuário (ex.: "Nenhuma tarefa atribuída no período selecionado.").

### 2.4 Fluxos de Erro

| Cenário | Código | Mensagem |
|---------|--------|----------|
| Usuário não autenticado | 401 | Autenticação necessária. |
| Perfil sem permissão para o dashboard | 403 | Acesso negado ao dashboard solicitado. |
| BU solicitada fora do escopo do admin local | 403 | Acesso negado à unidade de negócio. |
| Período inexistente | 404 | Período de reporte não encontrado. |
| Filtro inválido | 422 | Parâmetro de filtro inválido. |

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /dashboard/my-tasks` | Retorna tarefas, contadores e alertas do usuário autenticado. |
| `GET /dashboard/my-units` | Retorna resumo das BUs vinculadas ao admin local. |
| `GET /dashboard/all-units` | Retorna resumo global de todas as BUs (admin geral). |
| `GET /dashboard/emission-performance` | Retorna métricas e séries de performance de emissões. |

#### Parâmetros Comuns de Query

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `reporting_period_id` | `Integer` | Período de reporte. |
| `year` | `Integer` | Ano do reporte (alternativa ao período). |
| `month` | `Integer` | Mês do reporte (alternativa ao período). |
| `business_unit_id` | `Integer` | Filtra por BU. |

### 3.2 Schemas de Resposta

#### `MyTasksDashboardResponse`

```json
{
  "user_id": 42,
  "reporting_period": { "id": 7, "year": 2026, "period": 6, "period_type": "monthly" },
  "counts": {
    "pending": 5,
    "in_progress": 2,
    "completed": 18,
    "cancelled": 1,
    "overdue": 3
  },
  "tasks": [
    {
      "id": 123,
      "type": "fill",
      "status": "pending",
      "local_indicator": { "id": 10, "name": "Consumo de Diesel - Frota" },
      "business_unit": { "id": 5, "name": "Fábrica Norte" },
      "reporting_period": { "id": 7, "year": 2026, "period": 6 },
      "due_date": "2026-06-30",
      "is_overdue": true
    }
  ]
}
```

#### `MyUnitsDashboardResponse`

```json
{
  "reporting_period": { "id": 7, "year": 2026, "period": 6, "period_type": "monthly" },
  "business_units": [
    {
      "id": 5,
      "name": "Fábrica Norte",
      "counts": { "pending": 8, "in_progress": 3, "completed": 25, "overdue": 2 },
      "users": [
        { "id": 42, "name": "João Silva", "pending": 4, "completed": 10 }
      ],
      "overdue_global_indicators": [
        { "id": 10, "name": "Consumo de Diesel - Frota", "pending_since": "2026-06-20" }
      ]
    }
  ]
}
```

#### `AllUnitsDashboardResponse`

```json
{
  "reporting_period": { "id": 7, "year": 2026, "period": 6, "period_type": "monthly" },
  "global_counts": { "pending": 45, "in_progress": 12, "completed": 320, "overdue": 8 },
  "business_units": [
    {
      "id": 5,
      "name": "Fábrica Norte",
      "counts": { "pending": 8, "in_progress": 3, "completed": 25, "overdue": 2 }
    },
    {
      "id": 6,
      "name": "Fábrica Sul",
      "counts": { "pending": 5, "in_progress": 1, "completed": 30, "overdue": 0 }
    }
  ],
  "open_periods": 1,
  "active_users": 28
}
```

#### `EmissionPerformanceResponse`

```json
{
  "reporting_period": { "id": 7, "year": 2026, "period": 6, "period_type": "monthly" },
  "total_co2e": 1250.75,
  "unit": "tCO2e",
  "by_scope": [
    { "scope_id": 1, "scope_name": "Escopo 1", "total_co2e": 800.50 },
    { "scope_id": 2, "scope_name": "Escopo 2", "total_co2e": 450.25 }
  ],
  "by_category": [
    { "category_id": 3, "category_name": "Combustão Estacionária", "total_co2e": 600.00 }
  ],
  "monthly_evolution": [
    { "year": 2026, "month": 1, "total_co2e": 1100.00 },
    { "year": 2026, "month": 2, "total_co2e": 1150.00 }
  ],
  "by_business_unit": [
    { "business_unit_id": 5, "name": "Fábrica Norte", "total_co2e": 700.00 },
    { "business_unit_id": 6, "name": "Fábrica Sul", "total_co2e": 550.75 }
  ],
  "top_global_indicators": [
    { "local_indicator_id": 10, "name": "Consumo de Diesel - Frota", "total_co2e": 400.00 }
  ]
}
```

### 3.3 Telas

#### Tela "Minhas Tarefas"

- Cards de contadores no topo.
- Tabela de tarefas com colunas: tipo, indicador, BU, período, status, prazo, ações.
- Filtros laterais: status, tipo, período.
- Botão "Novo Lançamento" quando aplicável.

#### Tela "Minhas Unidades"

- Cards de contadores consolidados das BUs do admin.
- Lista de BUs com barras de progresso por status.
- Tabela de usuários responsáveis por BU.
- Seção de indicadores atrasados.

#### Tela "Todas as Unidades"

- Visão em cards ou tabela de todas as BUs.
- Gráfico de evolução de tarefas concluídas vs. pendentes.
- Drill-down para tarefas individuais.

#### Tela "Performance de Emissões"

- Filtros globais: ano, mês, BU, escopo, categoria.
- Gráficos: evolução temporal (linha), distribuição por escopo/categoria (pizza/barra), comparativo por BU (barra).
- Tabela de indicadores com maior contribuição.

## 4. Indicações de Testes

### 4.1 Autorização

- `preenchedor` acessa `/dashboard/my-tasks` com sucesso.
- `preenchedor` recebe 403 em `/dashboard/my-units`.
- `admin_local` acessa `/dashboard/my-units` apenas com suas BUs.
- `admin_local` recebe 403 ao tentar filtrar BU fora do seu escopo.
- `admin_geral` acessa `/dashboard/all-units` e `/dashboard/emission-performance`.
- Usuário sem token → 401.

### 4.2 Dados do Dashboard

- Período ausente usa o período atual ou último aberto.
- Tarefas concluídas não aparecem em "pendentes".
- Tarefas atrasadas são identificadas quando `end_date` < hoje e status != `completed`.
- Contadores de "Minhas Unidades" somam apenas tarefas das BUs do admin local.
- "Todas as Unidades" inclui todas as BUs, mesmo sem tarefas.

### 4.3 Performance de Emissões

- Total `tCO2e` corresponde à soma dos `EmissionResult` dos registros validados no período.
- Filtro por escopo retorna apenas categorias daquele escopo.
- Admin local vê apenas emissões das BUs vinculadas.
- Admin geral vê emissões de todas as BUs.
- Evolução mensal retorna série completa mesmo para meses sem registros (com valor zero).

### 4.4 Edge Cases

- Usuário sem tarefas → dashboard vazio.
- Período sem emissões → performance com totais zero.
- BU sem usuários vinculados → exibida com contadores zerados.

## 5. Critérios de Aceitação

- [ ] Dashboard "Minhas Tarefas" exibe tarefas do usuário autenticado com contadores e ações rápidas.
- [ ] Dashboard "Minhas Unidades" exibe apenas BUs vinculadas ao admin local.
- [ ] Dashboard "Todas as Unidades" exibe visão global para admin geral.
- [ ] "Performance de Emissões" apresenta totais, evolução e distribuição por escopo/categoria/BU.
- [ ] Acesso a dashboards é restrito por perfil (RBAC + ABAC por BU).
- [ ] Filtros por período e BU funcionam em todos os dashboards.
- [ ] Estados vazios são tratados com mensagens orientadoras.
- [ ] Dados de performance refletem apenas registros validados.

## 6. Dependências

- [SDD-011 — Modelagem de Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-012 — Modelagem de Associações Usuário-BU-LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md)
- [SDD-013 — Modelagem de Tarefas de Preenchimento e Validação](./SDD-013-modelagem-tarefas-preenchimento-validacao.md)
- [SDD-014 — Modelagem de Evidências](./SDD-014-modelagem-evidencias.md)
- [SDD-016 — Modelagem de Registros Automáticos e Integração DW](./SDD-016-modelagem-registros-automaticos-integracao-dw.md)
- [SDD-017 — Modelagem de Períodos de Fechamento Anual](./SDD-017-modelagem-periodos-fechamento-anual.md)
- [SDD-018 — Modelagem de Notificações por E-mail](./SDD-018-modelagem-notificacoes-email.md)

## 7. Decisões de Design

- **Dashboards contextuais por perfil:** a experiência é diferenciada conforme o papel do usuário, evitando sobrecarga de informação e garantindo isolamento de dados.
- **Agregações na API:** os dashboards consomem endpoints específicos que retornam dados já agregados, reduzindo lógica no frontend e facilitando cache.
- **Isolamento por BU via `user_business_unit`:** o admin local só visualiza BUs explicitamente vinculadas, mesmo que tenha permissão de dashboard.
- **Performance de emissões baseada em registros validados:** garante que apenas dados aprovados entrem nos indicadores gerenciais.
- **Período padrão inteligente:** quando não informado, o sistema usa o período corrente ou o último aberto, melhorando a usabilidade.
- **Sem persistência de dados de dashboard:** as agregações são calculadas sob demanda a partir das tabelas existentes (`task`, `emission_record`, `emission_result`, etc.).

## 8. Exemplos

### 8.1 Requisição de "Minhas Tarefas"

```http
GET /dashboard/my-tasks?reporting_period_id=7&status=pending
Authorization: Bearer <token>
```

### 8.2 Requisição de "Minhas Unidades"

```http
GET /dashboard/my-units?year=2026&month=6
Authorization: Bearer <token>
```

### 8.3 Requisição de "Todas as Unidades"

```http
GET /dashboard/all-units?year=2026&month=6
Authorization: Bearer <token>
```

### 8.4 Requisição de "Performance de Emissões"

```http
GET /dashboard/emission-performance?business_unit_id=5&year=2026&month=6
Authorization: Bearer <token>
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial dos dashboards de tarefas e performance de emissões. |
