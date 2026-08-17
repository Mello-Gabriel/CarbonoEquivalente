# SDD-109 — RF: Associação de Fatores de Emissão a Indicadores

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-109 |
| Título | RF: Associação de Fatores de Emissão a Indicadores |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Para calcular emissões, cada instância de indicador (`LocalIndicator`) precisa saber qual fator de emissão aplicar em um ano. Definir esse fator manualmente por instância, repetidamente, é trabalhoso e propenso a erros. Por outro lado, há casos em que uma instância específica exige um fator diferente do padrão.

### 1.2 Solução

Especificar dois níveis de associação de fator a indicador:

- **Fator padrão do molde** (`global_indicator_default_emission_factor`): definido no `GlobalIndicator` (molde) por ano, herdado por todas as instâncias `LocalIndicator`.
- **Override por instância** (`local_indicator_emission_factor`): definido em um `LocalIndicator` específico por ano, com **precedência** sobre o padrão do molde no cálculo.

A resolução do fator no cálculo (SDD-111) usa o override quando existir; caso contrário, o padrão do molde.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- Apenas **administrador geral** e **mantenedor de dados acessórios** criam/editam/excluem associações; demais perfis têm leitura.
- **Padrão do molde:** único por (`global_indicator_id`, `year`); `ar_version` default `AR5`.
- **Override:** único por (`local_indicator_id`, `year`); `ar_version` default `AR5`.
- A associação referencia um `emission_factor` existente; a exclusão do fator é bloqueada enquanto houver associações.
- O override tem precedência sobre o padrão do molde para o mesmo ano.
- Associações em lote são suportadas (SDD-113).
- Operações de escrita geram evento de auditoria (SDD-015).
- A consistência (instância ativa sem nenhum fator aplicável) é sinalizada pelos alertas de auditoria (SDD-112).

### 2.2 Fluxos Principais

#### Fluxo 1 — Definir fator padrão do molde
1. O usuário acessa o indicador (molde) e a aba de Fatores.
2. Seleciona o ano e o fator de emissão; opcionalmente ajusta `ar_version`.
3. O sistema valida unicidade por (`global_indicator_id`, `year`) e persiste; audita.

#### Fluxo 2 — Definir override por instância
1. O usuário acessa o `LocalIndicator` e a aba de Fatores.
2. Seleciona o ano e o fator; opcionalmente `ar_version`.
3. O sistema valida unicidade por (`local_indicator_id`, `year`) e persiste; audita.

#### Fluxo 3 — Resolver fator (consulta)
1. Para (`local_indicator_id`, `year`), o sistema retorna o override se existir; caso contrário, o padrão do molde do indicador correspondente.

### 2.3 Fluxos Alternativos e de Erro

- Associação duplicada (padrão por ano ou override por ano) → 409.
- Fator/indicador/instância inexistente → 404.
- Excluir fator referenciado por associação → 409.
- Sem permissão → 403.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/global-indicator-default-factors` | GET/POST | Lista (filtros `global_indicator_id`, `year`) / cria fator padrão do molde. |
| `/global-indicator-default-factors/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove fator padrão. |
| `/local-indicator-emission-factors` | GET/POST | Lista (filtros `local_indicator_id`, `year`) / cria override por instância. |
| `/local-indicator-emission-factors/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove override. |
| `/local-indicator-emission-factors/batch` | POST | Cria múltiplos overrides em lote (SDD-113). |
| `/local-indicators/{id}/factors` | GET | Detalhamento dos fatores efetivos (gás + CO₂e) da instância (SDD-112/SDD-114). |

### 3.2 Telas

- **Indicador (molde) > Fatores:** grade por ano com o fator padrão.
- **Indicador Local (`LocalIndicator`) > Fatores:** grade por ano com o override e indicação de herança do padrão do molde quando não houver override.
- Importação em lote e modal de erro.

### 3.3 Schemas

- `GlobalIndicatorDefaultEmissionFactorBase`: `global_indicator_id`, `emission_factor_id`, `year`, `ar_version` (default `AR5`), `notes?`.
- `LocalIndicatorEmissionFactorBase`: `local_indicator_id`, `emission_factor_id`, `year`, `ar_version` (default `AR5`), `notes?`.

## 4. Indicações de Testes

- Criar/editar/listar/excluir fator padrão e override.
- Unicidade: padrão por (`global_indicator_id`, `year`); override por (`local_indicator_id`, `year`).
- Precedência do override sobre o padrão no mesmo ano (validada no cálculo, SDD-111).
- Herança do padrão quando não há override.
- Excluir fator referenciado → 409; lote de overrides.
- Sem permissão → 403; escrita auditada.

## 5. Critérios de Aceitação

- [ ] É possível definir fator padrão do molde por (`global_indicator_id`, `year`).
- [ ] É possível definir override por instância por (`local_indicator_id`, `year`).
- [ ] O override tem precedência sobre o padrão no cálculo.
- [ ] Associações duplicadas são rejeitadas; fatores em uso não podem ser excluídos.
- [ ] Operações de escrita auditadas.

## 6. Dependências

- [SDD-007 — Modelagem de Fatores de Emissão](./SDD-007-modelagem-fatores-emissao.md)
- [SDD-008 — Modelagem de Indicadores](./SDD-008-modelagem-indicadores.md)
- [SDD-111 — RF: Cálculo de Emissões](./SDD-111-rf-calculo-emissoes.md)
- [SDD-112 — RF: Alertas e Auditoria](./SDD-112-rf-alertas-auditoria.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Padrão do molde + override por instância:** reduz o esforço de configuração (define-se uma vez no molde) e preserva a flexibilidade local.
- **Precedência do override:** garante que ajustes locais prevaleçam sem alterar o padrão global.
- **Unicidade por ano:** evita ambiguidade de qual fator aplicar em um período.
- **Nota de modelagem:** a tabela `global_indicator_default_emission_factor` define o fator de emissão **padrão do molde** (Indicador Geral), enquanto `local_indicator_emission_factor` registra o **override por instância** (Indicador Local). Ambas integram a modelagem de indicadores (SDD-008).

## 8. Exemplos

### 8.1 Override por instância

```http
POST /local-indicator-emission-factors
Content-Type: application/json

{
  "local_indicator_id": 42,
  "emission_factor_id": 12,
  "year": 2025,
  "ar_version": "AR5"
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial da associação de fatores a indicadores (padrão do molde + override por instância) com precedência e auditoria. |
