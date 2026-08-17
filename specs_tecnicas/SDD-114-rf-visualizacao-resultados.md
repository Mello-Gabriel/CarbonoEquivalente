# SDD-114 — RF: Visualização de Resultados de Emissão

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-114 |
| Título | RF: Visualização de Resultados de Emissão |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Após o cálculo, os usuários precisam consultar os resultados de emissão (por registro, gás e CO₂e) para conferência, fechamento e auditoria. Sem uma visualização dedicada:

- Não há como inspecionar o detalhamento por gás de um registro calculado.
- Conferir consumo, valor convertido e CO₂e exige consultas manuais.
- O rastreio entre registro de consumo e resultados fica disperso.

### 1.2 Solução

Especificar a **visualização de resultados de emissão**: listagem e detalhamento dos registros de consumo e de seus resultados por gás (com `fe_value`, `gwp_value`, `gas_emission` e `co2eq_emission`), além do detalhamento dos fatores efetivos por indicador local. Esta SDD trata da consulta operacional/auditoria de resultados; a visão agregada e gráfica de performance é tratada na SDD-124 (Dashboards).

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- A consulta respeita o escopo de visualização do usuário: usuários locais veem resultados de suas BUs; administradores e auditores têm visão ampla (auditores conforme BUs autorizadas).
- A listagem de registros suporta filtros por `local_indicator_id`, ano, mês, status e origem.
- O detalhamento de um registro exibe: consumo informado (`input_value`/`input_unit`), valor convertido (`corrected_value`/`corrected_unit`), status, e os resultados por gás.
- Cada resultado por gás exibe `fe_value`, `gas_emission`, `gwp_value` e `co2eq_emission`, com a `ar_version` aplicada e `calculated_at`.
- Os resultados refletem o último cálculo (recalcular substitui os resultados — SDD-111).
- A visualização é somente leitura.
- Exportação (CSV) do resultado consultado é suportada.

### 2.2 Fluxos Principais

#### Fluxo 1 — Listar e filtrar registros
1. O usuário acessa a tela de Resultados/Registros de Emissão.
2. Aplica filtros (indicador, período, status).
3. O sistema lista os registros com consumo, status e CO₂e total (quando calculado).

#### Fluxo 2 — Detalhar resultados de um registro
1. O usuário abre um registro calculado.
2. O sistema exibe os resultados por gás e os valores aplicados.

#### Fluxo 3 — Detalhar fatores efetivos de um indicador local
1. O usuário abre o `LocalIndicator`.
2. O sistema exibe a taxa efetiva de CO₂e por gás (via `/local-indicators/{id}/factors`).

### 2.3 Fluxos Alternativos e de Erro

- Registro sem cálculo → exibe consumo e status, sem resultados por gás.
- Registro/instância inexistente → 404.
- Usuário sem acesso à BU → 403/resultado vazio conforme política.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /emission-records` | Lista registros. Filtros: `local_indicator_id`, `year`, `month`, `status`, `source_type`. |
| `GET /emission-records/{id}` | Retorna o registro com seus resultados. |
| `GET /emission-results` | Lista resultados. Filtros: `emission_record_id`, `gas_id`, `ar_version`. |
| `GET /emission-results/{id}` | Retorna um resultado. |
| `GET /emission-records/{id}/results` | Resultados de um registro (atalho). |
| `GET /local-indicators/{id}/factors` | Taxa efetiva de CO₂e por gás do indicador local. |

### 3.2 Telas

- **Resultados de Emissão:** grade com período, indicador, BU, consumo, unidade, status e CO₂e total; filtros; ordenação por coluna; exportação CSV.
- **Detalhe do Registro:** consumo informado e convertido, status, e tabela de resultados por gás (`fe_value`, `gas_emission`, `gwp_value`, `co2eq_emission`, `ar_version`).
- **Fatores efetivos do Indicador Local:** tabela por gás com a taxa de CO₂e.

### 3.3 Schemas

- `EmissionResultResponse`: `id`, `emission_record_id`, `emission_factor_id`, `gas_id`, `ar_version`, `fe_value`, `gas_emission`, `gwp_value`, `co2eq_emission`, `calculated_at`.
- `EmissionRecordResponse`: conforme SDD-009 (inclui `corrected_value`/`corrected_unit`, `status`, `emission_results`).

## 4. Indicações de Testes

- Listar registros com filtros (indicador, período, status).
- Detalhar registro calculado → resultados por gás com valores corretos.
- Registro sem cálculo → sem resultados por gás.
- Detalhamento de fatores efetivos por `LocalIndicator`.
- Exportação CSV reflete os filtros aplicados.
- Acesso restrito por BU respeitado.

## 5. Critérios de Aceitação

- [ ] É possível listar e filtrar registros de emissão.
- [ ] O detalhe de um registro mostra consumo informado/convertido e resultados por gás.
- [ ] Cada resultado exibe `fe_value`, `gas_emission`, `gwp_value` e `co2eq_emission` com a `ar_version`.
- [ ] É possível consultar a taxa efetiva de CO₂e de um indicador local.
- [ ] A visualização é somente leitura e respeita o acesso por BU.
- [ ] Exportação CSV disponível.

## 6. Dependências

- [SDD-009 — Modelagem de Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)
- [SDD-111 — RF: Cálculo de Emissões](./SDD-111-rf-calculo-emissoes.md)
- [SDD-112 — RF: Alertas e Auditoria de Consistência](./SDD-112-rf-alertas-auditoria.md)
- [SDD-124 — RF: Dashboards de Tarefas e Performance](./SDD-124-rf-dashboards-tarefas-performance.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)

## 7. Decisões de Design

- **Resultados por gás auditáveis:** `fe_value` e `gwp_value` ficam gravados no resultado, permitindo conferência mesmo após mudanças nos cadastros mestre.
- **Separação consulta × dashboard:** esta SDD é orientada à conferência operacional/auditoria; a visão agregada e gráfica fica na SDD-124.
- **Somente leitura com exportação:** apoia fechamento e auditoria sem risco de alteração.

## 8. Exemplos

### 8.1 Resultados de um registro

```http
GET /emission-results?emission_record_id=123
```

Resposta:
```json
[
  {
    "id": 1,
    "emission_record_id": 123,
    "emission_factor_id": 12,
    "gas_id": 1,
    "ar_version": "AR5",
    "fe_value": 2.016,
    "gas_emission": 3024.0,
    "gwp_value": 1.0,
    "co2eq_emission": 3024.0,
    "calculated_at": "2026-06-15T10:30:00Z"
  }
]
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial da visualização de resultados de emissão (listagem, detalhamento por gás e fatores efetivos). |
