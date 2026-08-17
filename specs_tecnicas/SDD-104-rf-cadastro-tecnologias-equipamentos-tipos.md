# SDD-104 — RF: Cadastro de Tecnologias, Tipos de Equipamento e Equipamentos

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-104 |
| Título | RF: Cadastro de Tecnologias, Tipos de Equipamento e Equipamentos |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Tecnologias, tipos de equipamento e equipamentos definem *como* a emissão é gerada e determinam combustíveis e fatores de emissão aplicáveis. Sem cadastro controlado, indicadores e fatores não conseguem referenciar o ativo correto, e exclusões indevidas quebram a cadeia.

### 1.2 Solução

Disponibilizar a gestão (CRUD) de tecnologias, tipos de equipamento e equipamentos, restrita a perfis administrativos, com bloqueio de exclusão por dependência e auditoria.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- Apenas o **administrador geral** cria/edita/exclui essas entidades; demais perfis têm leitura.
- `technology.name` e `equipment_type.name` são únicos; `technology.activity_id` é opcional (1:1).
- `equipment_type` pertence a uma `technology`; `equipment` pertence a um `equipment_type` (unicidade (`equipment_type_id`, `code`)).
- Exclusões bloqueadas:
  - `technology` com tipos de equipamento, fatores de emissão ou instâncias de indicador → 409.
  - `equipment_type` com equipamentos ou combustíveis → 409.
  - `equipment` com indicadores → 409.
- Operações de escrita geram evento de auditoria (SDD-015).

### 2.2 Fluxos Principais

1. **Tecnologia:** o administrador informa `name`, `description` e, opcionalmente, a atividade associada.
2. **Tipo de equipamento:** seleciona a tecnologia e informa `name`/`description`.
3. **Equipamento:** seleciona o tipo de equipamento e informa `code`/`name`/`description`.
4. Cada operação é auditada.

### 2.3 Fluxos Alternativos e de Erro

- Nome/código duplicado → 409/400.
- Excluir com dependências → 409 (mensagem em português).
- Entidade inexistente → 404; sem permissão → 403.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/technologies` | GET/POST | Lista / cria tecnologias. |
| `/technologies/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove tecnologia. |
| `/equipment-types` | GET/POST | Lista (filtro `technology_id`) / cria tipos. |
| `/equipment-types/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove tipo. |
| `/equipment` | GET/POST | Lista (filtro `equipment_type_id`) / cria equipamentos. |
| `/equipment/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove equipamento. |

### 3.2 Telas

- **Configuração > Ativos > Tecnologias / Tipos de Equipamento / Equipamentos:** grades com filtros encadeados (tecnologia → tipo → equipamento), ordenação e modal de erro. Ações de escrita restritas ao administrador geral.

### 3.3 Schemas

- `TechnologyBase`: `activity_id?`, `name`, `description?`.
- `EquipmentTypeBase`: `technology_id`, `name`, `description?`.
- `EquipmentBase`: `equipment_type_id`, `code`, `name`, `description?`.

## 4. Indicações de Testes

- CRUD das três entidades; filtros `technology_id` e `equipment_type_id`.
- Unicidade: `technology.name`, `equipment_type.name`, (`equipment_type_id`, `code`).
- Bloqueios de exclusão (tecnologia/tipo/equipamento) → 409.
- Sem permissão → 403; escrita auditada.

## 5. Critérios de Aceitação

- [ ] CRUD de tecnologias, tipos e equipamentos disponível para o administrador geral.
- [ ] Filtros encadeados funcionam.
- [ ] Unicidades e bloqueios de exclusão respeitados.
- [ ] Operações de escrita auditadas.

## 6. Dependências

- [SDD-003 — Modelagem de Atividades e Tecnologias](./SDD-003-modelagem-atividades-tecnologias.md)
- [SDD-004 — Modelagem de Equipamentos, Tipos e Combustíveis](./SDD-004-modelagem-equipamentos-tipos-combustiveis.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **Cadastros encadeados por tecnologia:** tipo e equipamento derivam da tecnologia, centralizando a definição de ativos e simplificando a associação de fatores.
- **Escrita restrita ao administrador geral:** os ativos influenciam fatores e cálculos, exigindo governança central.

## 8. Exemplos

### 8.1 Criar equipamento

```http
POST /equipment
Content-Type: application/json

{
  "equipment_type_id": 1,
  "code": "CALD-01",
  "name": "Caldeira de Recuperação 1",
  "description": "Linha 1."
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do cadastro de tecnologias, tipos de equipamento e equipamentos com governança e auditoria. |
