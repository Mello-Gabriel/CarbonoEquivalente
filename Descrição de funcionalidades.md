# Descrição de funcionalidades

## Seções de funcionamento dos registros e governança

- Associa-se um indicador local a um (ou mais) usuário/os preenchedores e usuários validadores.
- Usuário recebe uma tarefa de preenchimento (via e-mail), derivada da associação do usuário a um indicador local (indicador2).
- Usuário preenchedor entra no sistema e visualiza na página inicial suas tarefas e porcentagem do que já finalizou (dashboard usuário local).
- Preenchimento manual — usuário associado faz o preenchimento — usuário preenchedor / usuário administrador da unidade.
- Inserção de evidências — usuário associado faz a inserção das evidências — usuário preenchedor / usuário administrador da unidade.
- Validação de informações — usuário associado visualiza as informações inseridas, confronta com evidências e realiza validação ou reprova com comentário — usuário validador / usuário administrador da unidade.
- Usuário que preencheu não pode validar o próprio preenchimento.
- Cada unidade de negócio tem seus usuários preenchedores, usuários validadores e usuário administrador local.

## Usuários

### Usuário preenchedor local

- Deve estar associado a ao menos uma unidade de negócio, mas pode ser associado a mais de uma.
- Pode ver somente suas tarefas de preenchimento.
- Pode ver o dashboard de usuário local.
- Deve preencher os registros manuais.
- Deve inserir evidências nos registros (manuais ou automáticos).

### Usuário validador local

- Deve estar associado a ao menos uma unidade de negócio, mas pode ser associado a mais de uma.
- Pode ver somente suas tarefas de validação.
- Pode ver o dashboard de usuário local.
- Deve validar os registros (manuais ou automáticos).

### Usuário administrador local

- Deve estar associado a ao menos uma unidade de negócio, mas pode ser associado a mais de uma.
- Pode ver todas as tarefas de preenchimento e validação local (dashboard administrativo local).
- Pode associar indicadores à sua unidade, virando indicadores locais.
- Pode associar indicadores locais a usuários preenchedores e validadores.
- Pode inserir dados, pode inserir evidências, pode validar dados e evidências. Mas não pode validar seus próprios dados e evidências.

### Usuário administrador geral

- Criar/editar/deletar itens que geram os indicadores globais e os indicadores locais.
- Criar/editar/deletar unidades de negócio, tipos de unidades de negócio.
- Criar/editar/deletar indicadores globais.
- Criar/editar/deletar dados de tabelas acessórias (GWP, FE, conversões, GJ).
- Pode ver dashboard administrativo geral (com quebra por unidades).
- Pode associar indicadores a uma ou mais unidades, virando indicadores locais.
- Pode inserir dados, pode inserir evidências, pode validar dados e evidências. Mas não pode validar seus próprios dados e evidências.
- Ver logs de ações de usuários.

### Usuário mantenedor de dados acessórios

- Criar/editar/deletar/aprovar dados e evidências de tabelas acessórias (GWP, FE, conversões, GJ).

### Usuário auditor

- Tem perfil para somente visualizar dados, evidências e logs.
- Usuário administrador deve definir quais unidades podem ter acesso para visualização.

## Governança para auditoria

- Todas as ações de usuários devem ser logadas no sistema, como usuário, data/hora, estado anterior, ação realizada, estado posterior.
- Os logs devem ser registrados para auditoria do inventário de GHG.
- Os logs devem ser visualizáveis pelos usuários associados ao indicador local (em uma janela que mostra e oculta essas informações).

## Tipos de registros de informações

### Granularidade

- A granularidade temporal é mensal.
- O preenchimento sempre deve ocorrer para o mesmo ano, meses passados até o último mês.
- Fechamentos anuais, impossibilidade de modificar os dados de anos anteriores.

### Rotina/Tarefas

- Sistema deve abrir mensalmente para preenchimento e validação (2ª a 3ª semana).
- Envio de tarefas para os associados àos indicadores locais/tarefas.
  - Envio de tarefas em e-mail e lembretes de preenchimento.

### Registros manuais

- Validação de dados na entrada (tipagem, formato, tamanho)
- Inserção manual pelos usuários preenchedores.
- Devem poder inserir dados em lote, como colar uma planilha de Excel, para vários indicadores e períodos.
- Deve ter evidências associadas, inseridas mensalmente ou anualmente.

### Registros automáticos

- São registros que vêm do DW no BigQuery (Lince/Jaguar) do GCP.
- São registros que precisam ser validados.
- São registros que, quando são validados, não podem ser alterados.
- São registros que necessitam de evidenciamento.

## Autorização e identificação de usuários

- Login somente com Microsoft Entra ID.
- Cada usuário deve ter sua unidade associada e seu perfil de usuário na criação do usuário.
- Administradores gerais devem poder criar/editar/deletar usuários.

## Dashboards de monitoramento

### Tarefas

- Usuários preenchedor e validador devem poder ver suas tarefas e avanços.
- Usuários administradores devem poder ver avanço de preenchimento e validação.

### Performance GHG

- Todos os usuários de unidades devem poder ver a performance em emissões de GHG de suas unidades.
- Administrador geral deve ter visualização de performance de emissões GHG geral e filtrando por unidades e outros filtros.

### Alertas

#### Registros manuais

- Painel de visualização de alertas de qualidade de dados manuais, para evindiar inconsistência de dados na entradas manuais.
  - Validação de dimensionalidade de dados (alerta de outliers).
  - Validação de ausência de valores.

#### Registros automáticos

- Alertas para garantir qualidade de informações no DW.
  - Alertas de alteração das tabelas de origem.
  - Alertas de ausências de dados esperados em tabelas de origem.
  - Alerta de novos dados nas entradas.
  - Alerta de ausência de indicadores para novos dados.
  - Visualização do que não está vindo em dados automáticos que precisaremos inserir em dados manuais.

#### Gerais

- Alertas de ausência de fatores de emissões para indicadores.
- Alertas de ausência de evidências e de aprovações.

