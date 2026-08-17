# Cadastros de Base

## Em resumo

Antes de medir emissões, o sistema precisa de um conjunto de **informações de referência**. São os cadastros que sustentam toda a classificação e o cálculo. Em geral são estáveis (mudam pouco) e mantidos por perfis administrativos.

## Por que importa

Esses cadastros garantem que todos falem a mesma língua: a mesma lista de escopos, as mesmas unidades, os mesmos fatores de emissão oficiais. Sem isso, cada área calcularia de um jeito e o inventário não seria comparável nem auditável.


## O que pode ser cadastrado

| Cadastro                                    | O que é                                                                                                                        | Para que serve                                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| **Escopos e categorias**                    | Classificação do GHG Protocol (Escopo 1, 2, 3 e suas categorias).                                                              | Organizar e consolidar as emissões.                                                          |
| **Unidades de negócio e áreas**             | A estrutura organizacional (com hierarquia) e as áreas operacionais. Cada unidade tem um **país** (classificação obrigatória). | Atribuir emissões e responsabilidades a cada parte da empresa e consolidar/filtrar por país. |
| **Atividades e tecnologias**                | As atividades que geram emissão e a tecnologia empregada.                                                                      | Conectar a operação aos fatores de emissão certos.                                           |
| **Equipamentos e combustíveis**             | Tipos de equipamento, equipamentos e os combustíveis que consomem.                                                             | Definir o que é medido em cada indicador.                                                    |
| **Conversões de unidade**                   | Fatores para converter, por combustível, de uma unidade para outra (ex.: litros → m³).                                         | Permitir lançar o consumo na unidade disponível e normalizá-lo.                              |
| **Gases e potenciais de aquecimento (GWP)** | A lista de gases e seu fator de conversão para CO₂ equivalente, por versão do IPCC.                                            | Calcular o CO₂e.                                                                             |
| **Fatores de emissão**                      | Quanto de cada gás é emitido por unidade consumida, por ano (e, quando necessário, por mês).                                   | Transformar consumo em emissão.                                                              |

## Regras importantes

- Cada item tem um **código único**, evitando duplicidade.
- Toda **unidade de negócio** exige a informação do **país** no cadastro — não é possível cadastrar uma BU sem país.
- Não é possível **excluir** um cadastro que esteja em uso (ex.: um combustível usado por indicadores). O sistema avisa, em português, o que está impedindo a exclusão.
- As **conversões de unidade** têm um sentido definido (de → para); se o consumo for lançado numa unidade sem conversão cadastrada, o sistema bloqueia e orienta o cadastro.
- Os **fatores de emissão** podem ser anuais ou mensais; quando há valor mensal, ele prevalece sobre o anual.
- Para acelerar a carga inicial e as atualizações anuais, é possível **cadastrar em lote** (inclusive colando uma planilha), com conferência item a item.

## Quem é responsável

- **Administrador geral:** cadastros estruturais (escopos, categorias, unidades, áreas, atividades, tecnologias, equipamentos).
- **Mantenedor de dados de referência:** cadastros técnicos de apoio (combustíveis, conversões, gases, GWP e fatores de emissão), incluindo a aprovação desses dados.
- Demais perfis: apenas consulta.

---

**Rastreabilidade (uso interno):** corresponde às especificações técnicas SDD-101 (escopos/categorias), SDD-102 (unidades/áreas), SDD-103 (atividades), SDD-104 (tecnologias/equipamentos), SDD-105 (combustíveis/conversões), SDD-106 (gases/GWP), SDD-107 (fatores de emissão) e SDD-113 (entrada em lote). Edições de regra de cadastro aqui devem ser refletidas nessas SDDs.
