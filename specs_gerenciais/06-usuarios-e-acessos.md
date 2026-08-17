# Usuários e Acessos

## Em resumo

O acesso ao sistema é feito com a **conta corporativa Microsoft** (Microsoft Entra ID). Cada pessoa tem um ou mais **perfis** e está vinculada às **unidades de negócio** às quais pode acessar. Isso define o que cada um vê e pode fazer.

## Por que importa

Garante que apenas colaboradores autorizados acessem o sistema, que cada um veja apenas os dados da sua responsabilidade e que toda ação fique associada a uma pessoa identificável — essencial para segurança e auditoria.

## Como funciona o acesso

- **Login corporativo:** a pessoa entra com a conta Microsoft da empresa; não há senha específica do sistema.
- **Primeiro acesso:** o usuário pode ser criado automaticamente no primeiro login, mas **sem permissões** até que um administrador defina seus perfis e unidades.
- **Perfis (o que pode fazer):**
	- Preenchedor
	- Validador
	- Administrador local
	- Administrador geral
	- Mantenedor de dados de referência
	- Auditor.
- **Unidades (onde pode atuar):** perfis operacionais só enxergam as unidades às quais estão vinculados; o administrador geral acessa todas; o auditor acessa as unidades autorizadas, apenas para leitura.
- **Desativação:** um usuário pode ser desativado (perde o acesso) sem apagar seu histórico de ações.

## Regras importantes

- Cada usuário tem e-mail único e, ao ser criado, deve receber **perfil e unidade**.
- Usuários inativos não conseguem entrar nem executar ações.
- O **administrador geral** gere usuários, perfis e acessos de toda a empresa; o **administrador local** gere apenas dentro das suas unidades.
- Toda criação, alteração e associação de perfil/unidade fica registrada na trilha de auditoria.

## Quem é responsável

- **Administrador geral:** gestão completa de usuários, perfis e acessos.
- **Administrador local:** gestão de usuários e acessos no escopo das suas unidades.

---

**Rastreabilidade (uso interno):** corresponde às especificações técnicas SDD-115 (login corporativo), SDD-116 (gestão de usuários e perfis) e SDD-117 (associação de usuários a unidades e indicadores). Conceitos relacionados em SDD-011. Edições aqui devem ser refletidas nessas SDDs.
