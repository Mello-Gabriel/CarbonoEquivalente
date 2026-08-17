# SDD-106 — RF: Cadastro de Gases e GWP

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-106 |
| Título | RF: Cadastro de Gases e GWP |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

O cálculo de CO₂e depende de cada gás e de seu GWP por versão de AR do IPCC. Sem cadastro controlado, os valores de GWP ficam dispersos, sem versão, comprometendo a auditabilidade e a reprodutibilidade do cálculo.

### 1.2 Solução

Disponibilizar a gestão (CRUD) de gases e de seus valores de GWP por versão de AR, restrita a perfis administrativos e ao mantenedor de dados acessórios, com bloqueio de exclusão por dependência e auditoria.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- Apenas **administrador geral** e **mantenedor de dados acessórios** criam/editam/excluem gases e GWP; demais perfis têm leitura.
- `gas_definition.column_name` é único; `display_name` obrigatório.
- Cada `gwp` referencia um gás e uma `ar_version`; a combinação (`gas_id`, `ar_version`) é única (um valor por gás por versão).
- A exclusão de um gás é bloqueada se houver GWP ou fatores de emissão (`emission_factor_gas`) vinculados → 409.
- Operações de escrita geram evento de auditoria (SDD-015).

### 2.2 Fluxos Principais

1. **Gás:** o usuário informa `column_name`, `display_name` e `formula?`; o sistema valida unicidade e persiste; audita.
2. **GWP:** o usuário seleciona o gás, informa `ar_version` e `gwp_value`; o sistema valida unicidade e persiste; audita.

### 2.3 Fluxos Alternativos e de Erro

- `column_name` duplicado ou GWP duplicado por (`gas_id`, `ar_version`) → 409/400.
- Excluir gás com GWP ou fatores vinculados → 409.
- Entidade inexistente → 404; sem permissão → 403.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/gas-definitions` | GET/POST | Lista / cria gases. |
| `/gas-definitions/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove gás. |
| `/gwp` | GET/POST | Lista (filtros `gas_id`, `ar_version`) / cria GWP. |
| `/gwp/{id}` | GET/PUT/DELETE | Detalha / atualiza / remove GWP. |

### 3.2 Telas

- **Configuração > Dados Acessórios > Gases:** grade com identificador técnico, nome de exibição e fórmula.
- **Configuração > Dados Acessórios > GWP:** grade com gás, versão de AR e valor; filtros por gás e versão.
- Ações de escrita restritas aos perfis autorizados; ordenação e modal de erro.

### 3.3 Schemas

- `GasDefinitionBase`: `column_name`, `display_name`, `formula?`.
- `GwpBase`: `gas_id`, `ar_version`, `gwp_value`.

## 4. Indicações de Testes

- CRUD de gases e GWP; filtros `gas_id` e `ar_version`.
- Unicidade de `column_name` e de (`gas_id`, `ar_version`).
- Excluir gás com GWP/fatores → 409.
- Sem permissão → 403; escrita auditada.

## 5. Critérios de Aceitação

- [ ] CRUD de gases e GWP disponível para administrador geral e mantenedor de dados acessórios.
- [ ] Cada gás tem no máximo um GWP por versão de AR.
- [ ] Exclusão de gás bloqueada quando referenciado.
- [ ] Operações de escrita auditadas.

## 6. Dependências

- [SDD-006 — Modelagem de Gases e GWP](./SDD-006-modelagem-gases-gwp.md)
- [SDD-011 — Usuários, Perfis e Autenticação](./SDD-011-modelagem-usuarios-perfis-autenticacao.md)
- [SDD-015 — Logs de Auditoria](./SDD-015-modelagem-logs-auditoria.md)

## 7. Decisões de Design

- **GWP versionado por AR:** permite recalcular/auditar emissões com a versão vigente e preservar histórico.
- **Gás como cadastro central:** evita duplicação de nomes de gases em fatores e resultados.

## 8. Exemplos

### 8.1 Criar GWP

```http
POST /gwp
Content-Type: application/json

{
  "gas_id": 2,
  "ar_version": "AR6",
  "gwp_value": 27.9
}
```

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Especificação inicial do cadastro de gases e GWP com governança e auditoria. |
