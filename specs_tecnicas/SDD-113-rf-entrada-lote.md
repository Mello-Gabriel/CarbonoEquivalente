# SDD-113 — RF: Entrada de Dados em Lote

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-113 |
| Título | RF: Entrada de Dados em Lote |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Cadastrar centenas de fatores de emissão, indicadores, áreas ou registros de consumo um a um é inviável. Os usuários frequentemente já possuem os dados em planilhas. Sem entrada em lote:

- A carga inicial e as atualizações periódicas (ex.: fatores anuais) são lentas e sujeitas a erro.
- Não há forma prática de colar dados de Excel para vários indicadores e períodos.

### 1.2 Solução

Especificar a **entrada de dados em lote** para entidades de cadastro e para lançamentos, via:

- Endpoints de criação em lote (`/*/batch`), que recebem uma lista de itens.
- Uma grade de edição em massa na interface, que permite **colar uma planilha** (TSV/CSV), revisar, validar e enviar.
- Relatório de erros por linha, sem bloquear o restante da revisão.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- A permissão para cada lote segue a do cadastro correspondente (ex.: fatores de emissão → administrador geral/mantenedor; áreas/indicadores → administrador geral). Ver SDD-101 a SDD-109.
- Cada item do lote é validado com as mesmas regras do cadastro individual (unicidade, FKs, obrigatoriedade, tipagem/formato).
- **Validação na entrada (interface):** ao colar a planilha, o sistema valida tipo, formato e tamanho dos campos por célula e destaca erros antes do envio.
- Lançamentos de consumo em lote criam registros em `draft` (`source_type = "manual"`) e seguem o workflow de validação (SDD-110); importações automáticas do DW seguem a SDD-121 (`imported`).
- O sistema retorna os itens criados e, quando aplicável, os erros por linha.
- Operações de escrita em lote geram eventos de auditoria (SDD-015), um por item criado.

### 2.2 Fluxos Principais

#### Fluxo 1 — Colar planilha e enviar
1. O usuário acessa a grade de entrada em massa da entidade.
2. Cola os dados copiados de uma planilha (linhas/colunas).
3. O sistema mapeia colunas, valida célula a célula e destaca inconsistências.
4. O usuário corrige as células sinalizadas.
5. O usuário envia o lote.
6. O sistema persiste os itens válidos e exibe o resultado (criados + erros por linha).

#### Fluxo 2 — Lote via API
1. O cliente envia uma lista de itens para o endpoint `/*/batch`.
2. O sistema cria os itens e retorna a coleção criada.

### 2.3 Fluxos Alternativos e de Erro

- Linha com FK inexistente, campo obrigatório ausente, tipo inválido ou violação de unicidade → erro na linha; demais linhas podem prosseguir conforme a política de transação adotada.
- Planilha com colunas fora do mapeamento esperado → solicitação de remapeamento/correção.
- Sem permissão → 403.
- Erros são apresentados em modal/realce, com mensagem por linha.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `POST /areas/batch` | Cria múltiplas áreas (com vínculos de BU). |
| `POST /global-indicators/batch` | Cria múltiplos indicadores (moldes). |
| `POST /emission-factors/batch` | Cria múltiplos fatores de emissão (com gases aninhados). |
| `POST /local-indicator-emission-factors/batch` | Cria múltiplos overrides de fator por instância. |
| `POST /emission-records/import` | Cria registros de consumo em lote (manual `draft` ou, na integração, `imported`). |

> A relação acima cobre os lotes de entrada e os lançamentos de consumo. Novos lotes seguem o mesmo padrão de lista de itens.

### 3.2 Telas

- **Grade de Entrada em Massa:** tabela editável com colagem de planilha, validação por célula, realce de erros, contadores de válidos/inválidos e botão Enviar.
- **Modal de Erros:** lista de erros por linha após o envio, com possibilidade de reenvio das linhas corrigidas.

### 3.3 Schemas

- Cada endpoint `/*/batch` recebe `list[<EntidadeBase>]` e retorna `list[<EntidadeResponse>]` (ver as SDDs de cadastro correspondentes).
- `BatchResult` (interface): `{ "created": int, "errors": [ { "row": int, "message": str } ] }`.

## 4. Indicações de Testes

- Criar lote válido de áreas/indicadores/fatores/overrides → todos criados.
- Lote com linha inválida → erro reportado na linha correspondente.
- Colar planilha com tipos inválidos → realce de células antes do envio.
- Lote de lançamentos cria registros em `draft`/`manual`.
- Sem permissão → 403; cada item criado gera auditoria.

## 5. Critérios de Aceitação

- [ ] Endpoints de lote disponíveis para áreas, indicadores, fatores de emissão e overrides de fator.
- [ ] A interface permite colar planilha, validar por célula e enviar em massa.
- [ ] Erros são reportados por linha sem descartar o trabalho de revisão.
- [ ] Lotes respeitam as permissões e regras de cada cadastro.
- [ ] Itens criados em lote são auditados.

## 6. Dependências

- [SDD-002 — Modelagem de Unidades de Negócio e Áreas](./SDD-002-modelagem-unidades-negocio-areas.md)
- [SDD-007 — Modelagem de Fatores de Emissão](./SDD-007-modelagem-fatores-emissao.md)
- [SDD-008 — Modelagem de Indicadores](./SDD-008-modelagem-indicadores.md)
- [SDD-009 — Modelagem de Registros e Resultados](./SDD-009-modelagem-registros-resultados.md)
- [SDD-107 — RF: Cadastro de Fatores de Emissão](./SDD-107-rf-cadastro-fatores-emissao.md)
- [SDD-109 — RF: Associação de Fatores a Indicadores](./SDD-109-rf-associacao-fatores-indicadores.md)
- [SDD-110 — RF: Lançamento de Consumo e Workflow de Validação](./SDD-110-rf-lancamento-consumo.md)
- [SDD-121 — RF: Registros Automáticos via DW/BigQuery](./SDD-121-rf-registros-automaticos-dw-bigquery.md)
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Lote como lista de itens:** mantém os endpoints simples e consistentes com o cadastro individual.
- **Colagem de planilha na interface:** atende ao fluxo real dos usuários, que já possuem os dados em Excel.
- **Erros por linha:** maximiza o aproveitamento da revisão, evitando reinício total a cada inconsistência.

## 8. Exemplos

### 8.1 Lote de overrides de fator

```http
POST /local-indicator-emission-factors/batch
Content-Type: application/json

[
  { "local_indicator_id": 42, "emission_factor_id": 12, "year": 2025 },
  { "local_indicator_id": 43, "emission_factor_id": 12, "year": 2025 }
]
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial da entrada de dados em lote (endpoints `/*/batch` e grade com colagem de planilha). |
