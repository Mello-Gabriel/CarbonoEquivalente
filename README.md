# CarbonoEquivalente

Sistema de Inventário de Gases de Efeito Estufa (GEE) — cadastro de fatores de emissão e indicadores, lançamento e validação de consumos, cálculo de emissões (CO₂e) e relatório consolidado do inventário, seguindo o GHG Protocol.

## Estado do projeto

Este repositório contém, no momento, a **especificação completa do sistema** (Specification-Driven Development — SDD), em **duas visões da mesma verdade**:

| Pasta | Para quem | O que contém |
|-------|-----------|--------------|
| [`specs_tecnicas/`](./specs_tecnicas/) | Time de desenvolvimento | Especificação completa: requisitos funcionais **e** modelagem de dados, com regras, fluxos, critérios de aceitação e contratos. É a **fonte de verdade**. |
| [`specs_gerenciais/`](./specs_gerenciais/) | Gestores e coordenadores | Tradução em **linguagem de negócio**: o que o sistema faz e por quê, sem modelagem de dados nem detalhes de tecnologia. |
| [`Descrição de funcionalidades.md`](./Descrição%20de%20funcionalidades.md) | Todos | Visão de negócio original (fonte primária de requisitos). |
| [`screenshots-ghg/`](./screenshots-ghg/) | Todos | Capturas de tela de um protótipo de referência das telas principais. |

A implementação (backend/frontend) ainda não foi iniciada — as SDDs são deliberadamente independentes de stack tecnológico.

## Como navegar

- **Quero entender o sistema para apresentar/decidir:** comece por [`specs_gerenciais/README.md`](./specs_gerenciais/README.md).
- **Quero desenvolver/implementar:** comece por [`specs_tecnicas/README.md`](./specs_tecnicas/README.md) e [`specs_tecnicas/SDD-000-introducao.md`](./specs_tecnicas/SDD-000-introducao.md).
- **Quero saber como manter e evoluir as especificações:** veja [`AGENTS.md`](./AGENTS.md).

## Sincronização entre as visões

As **specs gerenciais são derivadas das técnicas**. Quando as gerenciais forem editadas (pelos gestores), as mudanças de negócio devem ser refletidas nas specs técnicas correspondentes — cada documento gerencial traz uma seção **"Rastreabilidade"** indicando a quais especificações técnicas ele se refere. Ver `AGENTS.md` (seção 6.1).
