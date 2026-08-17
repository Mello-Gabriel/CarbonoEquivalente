# Monitoramento e Alertas

## Em resumo

O sistema oferece **painéis de acompanhamento**, **alertas** que apontam pendências e inconsistências, e uma **trilha de auditoria** completa. Tudo adaptado ao perfil de cada usuário.

## Painéis (dashboards)

- **Minhas tarefas (usuário local):** o que cada preenchedor/validador tem para fazer no período e quanto já concluiu.
- **Minhas unidades (administrador local):** progresso de preenchimento e validação das unidades sob sua responsabilidade, por responsável e por indicador.
- **Todas as unidades (administrador geral):** visão consolidada da empresa, com possibilidade de detalhar até a tarefa.
- **Performance de emissões:** total de CO₂e, evolução no tempo, distribuição por escopo/categoria e comparativo entre unidades. Considera apenas dados aprovados.

## Alertas

**Qualidade dos dados (lançamento manual):**
- Valores ausentes, zerados ou negativos.
- Valores muito fora do padrão histórico (possíveis erros / outliers).
- Falta de comprovantes (evidências) ou de aprovações.

**Consistência de configuração:**
- Indicadores ativos sem fator de emissão associado.
- Gases usados em fatores sem potencial de aquecimento (GWP) cadastrado.
- Registros aprovados ainda sem cálculo.

**Dados automáticos (Data Warehouse):**
- Mudança na estrutura das bases de origem.
- Dados esperados que não chegaram.
- Dados novos detectados na origem.
- Dados novos sem indicador correspondente.
- O que não vem pela automação e precisa de lançamento manual.

> Os alertas são sempre atuais: quando a causa é corrigida (valor preenchido, comprovante anexado, fator associado), o alerta desaparece.

## Trilha de auditoria (logs)

- Toda ação relevante é registrada: **quem** fez, **quando**, **o que mudou** (estado anterior e posterior).
- É possível consultar o histórico de uma informação específica, ou todas as ações de uma pessoa.
- Os responsáveis por um indicador local podem ver o histórico daquele indicador em um **painel que mostra/oculta** essas informações.
- Os registros de auditoria são **imutáveis** — ninguém edita ou apaga.
- O acesso amplo aos logs é restrito a administradores e auditores; cada um vê apenas o que está no seu alcance.

## Quem usa

- Todos veem os painéis e alertas pertinentes ao seu perfil e às suas unidades.
- Administradores e auditores têm a visão consolidada e ampla da auditoria.

---

**Rastreabilidade (uso interno):** corresponde às especificações técnicas SDD-124 (dashboards), SDD-125 (alertas de qualidade e de dados automáticos), SDD-112 (alertas de consistência) e SDD-120 (logs de auditoria). Conceitos relacionados em SDD-010 e SDD-015. Edições aqui devem ser refletidas nessas SDDs.
