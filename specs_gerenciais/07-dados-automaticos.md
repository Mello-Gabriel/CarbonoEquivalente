# Dados Automáticos

## Em resumo

Boa parte dos consumos já existe nas **bases de dados corporativas** (Data Warehouse). O sistema importa esses dados automaticamente, evitando redigitação, mas exige que cada registro importado seja **validado** antes de entrar oficialmente no inventário.

## Por que importa

- **Velocidade e qualidade:** elimina a digitação manual de centenas de registros e os erros que ela gera.
- **Rastreabilidade:** mantém o vínculo entre o dado original da base corporativa e o registro do inventário.
- **Confiança:** um dado importado não vira "oficial" sozinho — passa por conferência humana.

## O que o sistema faz

- **Fontes de dados:** configuram-se as origens corporativas (consulta, agendamento e como cada coluna se traduz em um lançamento).
- **Importação:** manual (sob demanda) ou agendada (periódica). Reexecutar não duplica registros já trazidos.
- **Validação obrigatória:** cada registro importado é conferido (campos obrigatórios, unidade, indicador correspondente). Só após aprovado ele se torna um lançamento oficial.
- **Imutabilidade:** uma vez validado, o registro automático não pode ser editado nem excluído — para correção, gera-se nova importação.
- **Preservação do original:** o dado bruto recebido fica guardado para auditoria.

## Regras importantes

- Cada fonte tem nome único; não se exclui uma fonte que já trouxe registros.
- Registros importados que falham na validação ficam pendentes, com os erros indicados, até serem corrigidos na origem ou reprocessados.
- O que **não** chega pela automação precisa ser lançado manualmente — o sistema ajuda a identificar essas lacunas (ver "Monitoramento e alertas").

## Quem é responsável

- **Administrador geral / mantenedor:** configura as fontes.
- **Preenchedor / validador da unidade:** valida os registros importados como faria com um lançamento manual.

---

**Rastreabilidade (uso interno):** corresponde à especificação técnica SDD-121 (registros automáticos via Data Warehouse). Conceitos relacionados em SDD-016. Alertas relacionados em SDD-125. Edições aqui devem ser refletidas nessas SDDs.
