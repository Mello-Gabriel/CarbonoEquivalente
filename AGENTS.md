# AGENTS.md — Especificações SDD do Sistema de Inventário GEE

## 1. Contexto e Objetivo

Este repositório (`CarbonoEquivalente`) contém as especificações de **Specification-Driven Development (SDD)** de um **Sistema de Inventário de Gases de Efeito Estufa (GEE)**, na raiz do projeto, ao lado do código de implementação (quando este existir).

As SDDs definem — de forma completa e independente de implementação — o comportamento esperado, a modelagem de dados e os requisitos funcionais do sistema. Elas são a **fonte de verdade** e devem ser suficientes, por si só, para orientar a construção do sistema, sem depender de nenhum código pré-existente.

> **Propósito das pastas de especificação:** concentrar as especificações SDD como fonte de verdade do sistema, mantendo-as organizadas e separadas do código de implementação — que reside em pastas próprias na raiz do repositório —, para facilitar discussões, revisões e evoluções documentais.

## 2. Estrutura de Arquivos

```
CarbonoEquivalente/            (raiz do repositório)
├── AGENTS.md                    <- este arquivo
├── README.md                    <- guia de navegação das duas pastas
├── Descrição de funcionalidades.md  <- visão de negócio (fonte primária de requisitos)
├── specs_tecnicas/              <- FONTE DE VERDADE (especificações completas)
│   ├── README.md                <- índice das especificações
│   ├── SDD-GUIA-INTEGRACAO.md   <- guia de dependências e manutenção
│   ├── DIAGRAMA-ER.md           <- diagrama entidade-relacionamento
│   ├── SDD-000 a SDD-018        <- modelagem de dados
│   └── SDD-101 a SDD-126        <- requisitos funcionais
├── specs_gerenciais/            <- versões em linguagem de negócio (para gestores)
│   └── ... (documentos temáticos, sem modelagem/tecnologia)
└── (pastas de implementação: backend/, frontend/, etc. — a definir)
```

| Faixa | Tipo |
|-------|------|
| SDD-000 | Introdução e diretrizes |
| SDD-001 a SDD-099 | Modelagem de banco de dados |
| SDD-100 em diante | Requisitos funcionais |

> **Duas visões da mesma verdade:** `specs_tecnicas/` é a especificação completa (modelagem + requisitos). `specs_gerenciais/` é a tradução em linguagem de negócio para gestores/coordenadores, **sem** modelagem de dados e sem referências a implementação ou código-fonte. Ver a regra de sincronização na seção 6.

## 3. Padrão de Especificação SDD

Toda SDD deve seguir a estrutura abaixo:

1. **Identificação** — ID, título, versão, status, data.
2. **Contexto e Motivação**
   - 1.1 Dor
   - 1.2 Solução
3. **Comportamento Esperado** — regras, fluxos principais, alternativos e de erro.
4. **Modelagem de Dados** ou **API / Interface** — tabelas, endpoints, schemas, telas.
5. **Indicações de Testes** — unitários, integração, e2e, edge cases.
6. **Critérios de Aceitação** — condições verificáveis.
7. **Dependências** — outras SDDs relacionadas.
8. **Decisões de Design** — escolhas, trade-offs e débitos técnicos.
9. **Exemplos** — payloads, queries, fluxos (quando relevante).

## 4. Fontes de Verdade

As próprias SDDs são a fonte de verdade do sistema. Em caso de conflito entre documentos, priorizar nesta ordem:

1. **SDD-000** — modelo canônico de entidades, status e perfis, e resolução de conflitos transversais.
2. **`specs_tecnicas/`** (SDDs de modelagem e requisitos) — comportamento, contratos e modelagem detalhados.
3. **`Descrição de funcionalidades.md`** — visão de negócio e fonte primária de requisitos.
4. **`specs_gerenciais/`** — linguagem de negócio derivada das técnicas.

## 5. Decisões Transversais

- **Autenticação:** requisito do sistema, **exclusivamente via Microsoft Entra ID** (ver SDD-011/SDD-115).
- **Idioma das mensagens:** a API retorna mensagens em português para exclusões bloqueadas e em inglês para erros genéricos do framework de API/ORM.
- **Deleção:** predominância de `RESTRICT` no banco + verificação manual na camada de API, retornando mensagem detalhada em português quando há registros dependentes.
- **Soft delete:** não existe; exclusões são físicas, salvo quando a FK impede.
- **Cálculo de emissões:** manual por ação do usuário (`POST /emission-records/{id}/calculate`), não automático ao salvar.
- **Conversão de unidade:** unidirecional (`from_unit → to_unit`), cadastrada explicitamente em `UnitConversion`.
- **Indicador Geral (`global_indicator`) / Indicador Local (`local_indicator`):** separação entre molde/template ("o que medir") e instância operacional por BU + tecnologia ("onde medir"). O nome de exibição (front/negócio) é "Indicador Geral"/"Indicador Local"; o nome no backend é `global_indicator`/`local_indicator`.

## 6. Regras de Manutenção

- Toda alteração de comportamento, modelo ou contrato de API deve ser refletida na(s) SDD(s) correspondente(s).
- Ao alterar uma SDD, verifique as dependências no [SDD-GUIA-INTEGRACAO.md](./specs_tecnicas/SDD-GUIA-INTEGRACAO.md) e propague mudanças quando necessário.
- Ao criar uma nova SDD:
  - Use o próximo ID disponível na faixa correta.
  - Siga o padrão de estrutura da seção 3.
  - Atualize o `specs_tecnicas/README.md` e o `specs_tecnicas/SDD-GUIA-INTEGRACAO.md`.
- Use links relativos (`./SDD-XXX.md`) ao referenciar outras SDDs dentro de `specs_tecnicas/`.
- Mantenha a versão da SDD atualizada conforme regras no guia de integração.

### 6.1 Sincronização gerenciais → técnicas

- `specs_tecnicas/` é a **fonte de verdade**. `specs_gerenciais/` é derivada dela.
- O usuário (gestor) edita primariamente os documentos de `specs_gerenciais/`. Cada documento gerencial traz, ao final, uma seção **"Rastreabilidade"** mapeando seus tópicos às SDDs técnicas correspondentes.
- Quando um documento gerencial for alterado, **reflita a mudança nas SDDs técnicas indicadas na rastreabilidade** daquele documento (regras de negócio, fluxos, critérios de aceitação) — sem reintroduzir, nas gerenciais, modelagem de dados, nomes de tabelas/colunas, endpoints ou referências a implementação/código-fonte.
- Ao alterar uma SDD técnica que tenha reflexo de negócio, atualize também o documento gerencial correspondente.

## 7. Convenções de Numeração

| Faixa | Uso |
|-------|-----|
| SDD-000 | Introdução |
| SDD-001–SDD-099 | Modelagem de dados |
| SDD-100+ | Requisitos funcionais |
| SDD-GUIA-INTEGRACAO | Guia de integração (sem numeração sequencial) |

## 8. Documentos de Referência Obrigatórios

Antes de trabalhar nesta pasta, leia:

- [specs_tecnicas/SDD-000-introducao.md](./specs_tecnicas/SDD-000-introducao.md) — glossário, convenções e modelo canônico
- [specs_tecnicas/SDD-GUIA-INTEGRACAO.md](./specs_tecnicas/SDD-GUIA-INTEGRACAO.md) — dependências e fluxo de manutenção
- [specs_tecnicas/README.md](./specs_tecnicas/README.md) — índice geral
- [specs_gerenciais/README.md](./specs_gerenciais/README.md) — visão de negócio para gestores

## 9. Glossário Rápido

| Termo | Significado |
|-------|-------------|
| GEE | Gases de Efeito Estufa |
| GHG Protocol | Protocolo de Gases de Efeito Estufa |
| Scope | Escopo de emissão (1, 2, 3) |
| Category | Categoria de emissão |
| BU | Business Unit / Unidade de Negócio |
| Indicador Geral (`global_indicator`) | Molde/template do indicador — "o que medir" |
| Indicador Local (`local_indicator`) | Instância operacional por BU + tecnologia — "onde medir" |
| FE | Fator de Emissão |
| GWP | Global Warming Potential |
| CO₂e | Dióxido de Carbono equivalente |
| WTT | Well-to-Tank |
| AR | Assessment Report (IPCC) |

## 10. Histórico de Criação

| Data | Ação |
|------|------|
| 2026-06-15 | Criação das 24 SDDs iniciais (modelagem de dados + requisitos funcionais). |
| 2026-06-15 | Criação do guia de integração (`SDD-GUIA-INTEGRACAO.md`). |
| 2026-06-15 | Consolidação das especificações na pasta `sdd_ghg/`. |
| 2026-06-15 | Criação deste `AGENTS.md`. |
| 2026-06-15 | Cobertura de gaps de especificação: criação dos arquivos de modelagem SDD-001, SDD-003 a SDD-007 e das RF SDD-101 a SDD-107, SDD-109, SDD-112, SDD-113 e SDD-114, antes apenas referenciados. |
| 2026-06-16 | Validação cruzada e harmonização de todas as SDDs: SDD-000 com modelo canônico e resolução de conflitos; unificação de `user_local_indicator`; alinhamento de `emission_record`/`reporting_period`/status; `global_indicator_default_emission_factor`; validação de evidências; criação da SDD-126 (relatório/exportação). |
| 2026-06-16 | Organização em duas pastas: `specs_tecnicas/` (fonte de verdade) e `specs_gerenciais/` (linguagem de negócio para gestores), com regra de sincronização gerenciais → técnicas. |
