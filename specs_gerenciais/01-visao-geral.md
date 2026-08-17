# Visão Geral do Sistema

## Em resumo

O sistema apoia a construção do **inventário corporativo de emissões de gases de efeito estufa (GEE)**. Ele organiza, mês a mês, a coleta dos dados de consumo de cada unidade, calcula as emissões correspondentes em CO₂ equivalente e mantém tudo comprovado e auditável — do lançamento até o fechamento anual.

## Dor que pretende solucionar

O processo atual do inventário de GEE é intensivo em trabalho manual, depende de profissionais com conhecimento técnico em Python e Engenharia de Dados para atividades operacionais, possui fragilidades de governança/rastreabilidade e limita a ampliação da frequência do inventário completo, especialmente no Escopo 3, onde se concentra a maior parte das informações manuais.

O inventário de gases de efeito estufa é um processo base para o monitoramento de metas e compromissos.

## Por que importa

- **Confiabilidade:** cada número do inventário tem origem rastreável, comprovante anexado e histórico de quem fez o quê.
- **Governança:** separa claramente quem preenche dados de quem os aprova, reduzindo erros e garantindo a integridade exigida em auditorias. Garante que as áreas geradoras saibam e aprovem o que está sendo reportado.
- **Eficiência:** centraliza informações que hoje vivem em planilhas dispersas e automatiza parte da coleta a partir das bases corporativas.

## Quem usa o sistema (perfis)

| Perfil                                | O que faz                                                                                                            |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Preenchedor**                       | Lança os consumos da sua unidade e anexa comprovantes.                                                               |
| **Validador**                         | Confere os dados contra os comprovantes e aprova ou devolve com justificativa.                                       |
| **Administrador local**               | Coordena a sua unidade: define responsáveis, acompanha o progresso e também preenche/valida (nunca o próprio dado).  |
| **Administrador geral**               | Cuida das configurações globais, de todas as unidades e tem a visão consolidada da empresa.                          |
| **Mantenedor de dados de referência** | Mantém e aprova as tabelas técnicas de apoio (fatores de emissão, potenciais de aquecimento, conversões de unidade). |
| **Auditor**                           | Apenas consulta dados, comprovantes e histórico, nas unidades autorizadas.                                           |

> **Regra de ouro de governança:** quem preenche um dado **não pode** validar esse mesmo dado.

## Conceitos principais (em linguagem simples)

- **Escopo e categoria:** a classificação das emissões segundo o GHG Protocol (Escopo 1, 2 e 3 e suas categorias).
- **Unidade de negócio (BU) e área:** a estrutura organizacional à qual as emissões são atribuídas.
- **Indicador Geral:** "o que medir" — um modelo padrão de medição (ex.: consumo de diesel em caldeiras).
- **Indicador Local:** "onde medir" — a aplicação de um Indicador Geral em uma unidade específica (unidade + tecnologia). É nele que os dados são, de fato, preenchidos.
- **Fator de emissão:** quanto de cada gás é emitido por unidade consumida. É o que transforma "litros de combustível" em "emissões".
- **GWP (potencial de aquecimento global):** converte cada gás em CO₂ equivalente, conforme a versão de referência do IPCC.
- **Evidência:** o comprovante (fatura, nota, relatório) que sustenta um valor lançado.

## O ciclo mensal (como o sistema funciona no dia a dia)

1. **Abertura do mês:** o período é aberto para preenchimento (idealmente na 2ª–3ª semana do mês).
2. **Tarefas:** cada responsável recebe, por e-mail, suas tarefas de preenchimento e validação.
3. **Preenchimento:** o preenchedor lança os consumos (ou eles chegam automaticamente das bases corporativas) e anexa comprovantes.
4. **Validação:** o validador confere e aprova — ou devolve com comentário para correção.
5. **Cálculo:** sobre os dados aprovados, o sistema calcula as emissões em CO₂e.
6. **Acompanhamento:** painéis mostram o progresso e a performance de emissões; alertas sinalizam pendências e inconsistências.
7. **Fechamento:** ao final, o mês é fechado e, no encerramento do ano, o inventário anual é consolidado e congelado.

Só é permitido preencher dados do **ano corrente, em meses já encerrados** — não se lançam meses futuros. Depois de fechado, um período não aceita alterações; anos travados ficam protegidos definitivamente.

## Acesso

O login é feito **exclusivamente com a conta corporativa Microsoft** (Microsoft Entra ID). Cada pessoa recebe um ou mais perfis e as unidades às quais tem acesso. Quem não está ativo não consegue entrar.

---

**Rastreabilidade (uso interno):** corresponde às especificações técnicas SDD-000 (introdução e conceitos), SDD-011 (usuários e perfis) e às visões consolidadas do ciclo (SDD-110, SDD-111, SDD-122). Edições de conceito/perfil aqui devem ser refletidas nessas SDDs.
