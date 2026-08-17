# Períodos e Fechamento

## Em resumo

O inventário é organizado por **períodos mensais**. Cada mês é aberto para preenchimento, depois fechado e, ao final do ano, o exercício é consolidado e **travado** — impedindo alterações em dados já encerrados.

## Por que importa

Sem controle de períodos, qualquer pessoa poderia alterar dados de meses ou anos anteriores a qualquer momento, quebrando a confiança no inventário. O fechamento garante que um número, uma vez divulgado, permaneça íntegro.

## O que o sistema faz

- **Abrir mês:** habilita o período para lançamentos.
- **Fechar mês:** encerra o período; novos lançamentos e edições ficam bloqueados (mas a consulta continua).
- **Reabrir mês:** permitido para um mês fechado, desde que o ano não esteja travado.
- **Travar mês:** torna o fechamento definitivo (não reabre mais).
- **Fechamento anual:** encerra o ano, fechando automaticamente os meses ainda abertos.
- **Trava anual:** protege o ano em definitivo; anos anteriores também ficam protegidos contra reabertura.

## Regras importantes

- Cada mês de cada ano é único.
- Só é permitido preencher o **ano corrente, em meses já encerrados**.
- A **janela ideal de preenchimento** é a 2ª–3ª semana do mês; fora dela, em período aberto, o lançamento é aceito porém sinalizado como fora do prazo.
- Não é possível travar um ano que ainda tenha algum mês aberto.
- Períodos fechados ou travados — e anos anteriores a um ano travado — não aceitam alterações nos dados.

## Quem é responsável

- **Administrador geral** (e administrador local, no escopo da sua unidade, conforme a política definida): abertura, fechamento e travamento de períodos.

---

**Rastreabilidade (uso interno):** corresponde à especificação técnica SDD-122 (períodos e fechamento anual). Conceitos relacionados em SDD-017. Edições aqui devem ser refletidas nessas SDDs.
