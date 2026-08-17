# Coleta e Validação de Dados

## Em resumo

É o coração do sistema: o **lançamento dos consumos**, sua **comprovação** com evidências, a **validação** por uma segunda pessoa e o **cálculo** das emissões. Tudo segue um fluxo controlado, com separação clara entre quem preenche e quem aprova.

## Por que importa

Garante que apenas dados conferidos e comprovados entrem no inventário, com rastreabilidade total — requisito central para auditorias e para a credibilidade dos números divulgados.

## O fluxo de um lançamento

1. **Rascunho:** o preenchedor informa o consumo do período (valor e unidade). Se a unidade for diferente da exigida pelo fator de emissão, o sistema converte automaticamente.
2. **Comprovação:** o preenchedor anexa as evidências (faturas, notas, relatórios) — mensais ou anuais.
3. **Envio para validação:** ao concluir, o registro é enviado e fica bloqueado para edição.
4. **Validação:** o validador confere os dados contra as evidências e **aprova** ou **reprova com comentário** (devolvendo para correção).
5. **Cálculo:** sobre o registro aprovado, o sistema calcula as emissões por gás e o total em CO₂ equivalente.

## Estados de um registro

- **Rascunho** → **Enviado** → **Validado** → **Calculado**
- **Reprovado** (volta para correção) — sempre com justificativa.
- **Importado** (veio de fonte automática; ver documento "Dados automáticos").

## Regras importantes

- **Quem preenche não valida o próprio registro.** Uma pessoa pode ter os dois papéis, mas nunca no mesmo dado.
- Reprovar **exige comentário** explicando o motivo.
- Só se lança o **ano corrente, em meses já encerrados**; não se lançam meses futuros.
- A janela ideal de preenchimento é a 2ª–3ª semana do mês; lançamentos fora desse prazo são permitidos mas **sinalizados**.
- Registros de **períodos fechados ou travados** não podem ser alterados.
- Registros **importados automaticamente** não são editáveis manualmente.
- **Lançamento em lote:** é possível colar uma planilha para preencher vários indicadores e períodos de uma vez, com conferência por linha.
- O cálculo usa o fator de emissão vigente (exceção da unidade tem prioridade sobre o padrão; fator mensal tem prioridade sobre o anual) e registra os valores aplicados, para auditoria.

## Evidências (comprovantes)

- Cada registro (ou indicador local) pode ter um ou mais comprovantes anexados, com indicação do período e se são mensais ou anuais.
- As evidências também passam por **aprovação/reprovação**, e quem enviou não pode aprová-las.
- Não é possível excluir um registro ou indicador que ainda tenha comprovantes vinculados.

## Quem é responsável

- **Preenchedor / administrador local:** lança consumos e anexa evidências.
- **Validador / administrador local:** valida dados e evidências (nunca os próprios).

---

**Rastreabilidade (uso interno):** corresponde às especificações técnicas SDD-110 (lançamento e workflow), SDD-111 (cálculo de emissões), SDD-113 (entrada em lote), SDD-118 (tarefas de preenchimento/validação) e SDD-119 (evidências). Edições aqui devem ser refletidas nessas SDDs.
