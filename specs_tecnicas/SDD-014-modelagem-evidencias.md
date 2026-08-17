# SDD-014 — Modelagem de Evidências

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-014 |
| Título | Modelagem de Evidências |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Modelagem de Dados |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Os registros de consumo (`EmissionRecord`) e as instâncias operacionais (`LocalIndicator`) representam valores informados ao sistema, mas não há rastreabilidade dos documentos que comprovam esses dados (faturas, notas fiscais, relatórios de medição, planilhas internas, etc.). Sem uma entidade dedicada:

- Auditores não conseguem vincular um lançamento ao seu comprovante.
- Múltiplos arquivos acabam perdidos em anexos genéricos fora do sistema.
- Não é possível saber a que período (mês/ano) ou nível de agregação (mensal/anual) uma evidência se refere.

### 1.2 Solução

Criar a tabela `evidence`, que representa um anexo vinculado a um `EmissionRecord` ou a um `LocalIndicator`. Uma mesma entidade pode possuir várias evidências, e cada evidência registra metadados do arquivo, sua granularidade temporal e quem o enviou.

## 2. Comportamento Esperado

### 2.1 Regras de Negócio

- Toda evidência deve estar vinculada a **exatamente uma** entidade: `EmissionRecord` **ou** `LocalIndicator`.
- Uma mesma entidade pode possuir **múltiplas evidências**.
- `granularity` é obrigatória e aceita apenas `"monthly"` ou `"annual"`.
- Quando `granularity = "monthly"`, o campo `month` é obrigatório (1–12).
- Quando `granularity = "annual"`, o campo `month` deve ser nulo.
- `year` é obrigatório.
- `file_path`, `file_name`, `file_type` e `size` são obrigatórios.
- `size` representa o tamanho do arquivo em bytes e deve ser maior ou igual a zero.
- `uploaded_by` é obrigatório e referencia `user.id` (autenticação via Entra ID — ver [SDD-000 §7.7](./SDD-000-introducao.md)).
- `status` controla a validação da evidência: `pending` (enviada), `approved` (aprovada), `rejected` (reprovada). Ao reprovar, `rejection_reason` é obrigatório.
- `validated_by`/`validated_at` registram quem validou e quando. **Quem enviou a evidência não pode validá-la** (segregação de funções — regra aplicada na API, SDD-119).
- `notes` é opcional.
- `created_at` é preenchido automaticamente pelo servidor.
- Não é possível alterar o vínculo (`emission_record_id` ou `local_indicator_id`) após a criação.

### 2.2 Fluxos Principais

#### Criação de evidência vinculada a um registro de emissão

1. O usuário informa o arquivo, o vínculo com `EmissionRecord`, a granularidade, o ano e, se aplicável, o mês.
2. O sistema armazena o arquivo e persiste os metadados em `evidence`.
3. O sistema valida a consistência entre `granularity` e `month`.

#### Criação de evidência vinculada a uma instância de indicador

1. O usuário informa o arquivo, o vínculo com `LocalIndicator`, a granularidade e o período.
2. O sistema persiste os metadados e aplica as mesmas regras de validação temporal.

### 2.3 Fluxos de Erro

- Vinculação ausente ou ambígua (`emission_record_id` e `local_indicator_id` ambos nulos ou ambos preenchidos) → 422.
- `granularity` inválida → 422.
- `granularity = "monthly"` sem `month` → 422.
- `granularity = "annual"` com `month` preenchido → 422.
- `month` fora do intervalo 1–12 → 422.
- Entidade vinculada inexistente → 404.

## 3. Modelagem de Dados

### 3.1 Tabela `evidence`

| Coluna | Tipo | Obrigatório | Constraints | Descrição |
|--------|------|-------------|-------------|-----------|
| `id` | `Integer` | Sim | PK, autoincremento | Identificador interno. |
| `emission_record_id` | `Integer` | Não | FK → `emission_record.id`, `RESTRICT` | Registro de emissão vinculado. |
| `local_indicator_id` | `Integer` | Não | FK → `local_indicator.id`, `RESTRICT` | Instância do indicador vinculada. |
| `file_path` | `String` | Sim | não nulo | Caminho ou identificador do arquivo no storage. |
| `file_name` | `String` | Sim | não nulo | Nome original do arquivo. |
| `file_type` | `String` | Sim | não nulo | Tipo MIME ou extensão do arquivo. |
| `size` | `Integer` | Sim | não nulo, >= 0 | Tamanho do arquivo em bytes. |
| `granularity` | `String` | Sim | não nulo | `"monthly"` ou `"annual"`. |
| `year` | `Integer` | Sim | não nulo | Ano de referência da evidência. |
| `month` | `Integer` | Não | nullable, 1–12 | Mês de referência (obrigatório quando mensal). |
| `uploaded_by` | `Integer` | Sim | FK → `user.id`, `RESTRICT` | Usuário que enviou o arquivo. |
| `status` | `String` | Sim | default="pending" | Status de validação: `pending`, `approved`, `rejected`. |
| `validated_by` | `Integer` | Não | FK → `user.id`, `SET NULL` | Usuário que aprovou/reprovou. |
| `validated_at` | `DateTime` | Não | nullable | Data/hora da validação. |
| `rejection_reason` | `String` | Não | nullable | Motivo da reprovação (obrigatório quando `rejected`). |
| `notes` | `String` | Não | nullable | Observações sobre a evidência. |
| `created_at` | `DateTime` | Sim | `server_default=func.now()` | Data de criação. |

**Constraints adicionais:**
- `CHECK ((emission_record_id IS NOT NULL) XOR (local_indicator_id IS NOT NULL))` — garante vínculo único e obrigatório.
- `CHECK (granularity IN ('monthly', 'annual'))`.
- `CHECK (size >= 0)`.
- `CHECK (month IS NULL OR (month >= 1 AND month <= 12))`.
- `CHECK ((granularity = 'monthly' AND month IS NOT NULL) OR (granularity = 'annual' AND month IS NULL))`.
- `CHECK (status IN ('pending', 'approved', 'rejected'))`.
- `CHECK (status <> 'rejected' OR rejection_reason IS NOT NULL)` — motivo obrigatório na reprovação.

**Relacionamentos:**
- `emission_record` → `EmissionRecord` (N:1).
- `local_indicator` → `LocalIndicator` (N:1).

### 3.2 Diagrama Conceitual

```text
+----------------+       +----------------+       +----------------+
| EmissionRecord |<------|    Evidence    |------>|   LocalIndicator   |
+----------------+  0:N  +----------------+  N:0  +----------------+
```

> Uma evidência pertence a um único lado do relacionamento por vez.

## 4. API / Interface

### 4.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /evidences` | Lista evidências com filtros. |
| `GET /evidences/{id}` | Retorna uma evidência. |
| `POST /evidences` | Cria uma nova evidência (upload de arquivo + metadados). |
| `PUT /evidences/{id}` | Atualiza metadados editáveis (nome, notas, granularidade, ano, mês). |
| `DELETE /evidences/{id}` | Remove a evidência e, opcionalmente, o arquivo no storage. |
| `GET /emission-records/{id}/evidences` | Lista evidências de um `EmissionRecord`. |
| `GET /local-indicators/{id}/evidences` | Lista evidências de um `LocalIndicator`. |

- `GET /evidences` aceita filtros por `emission_record_id`, `local_indicator_id`, `year`, `month`, `granularity`, `file_type`, `uploaded_by`.

### 4.2 Schemas

- `EvidenceBase`: `emission_record_id` (opcional), `local_indicator_id` (opcional), `file_path`, `file_name`, `file_type`, `size`, `granularity`, `year`, `month` (opcional), `uploaded_by`, `notes` (opcional).
- `EvidenceCreate`: estende `EvidenceBase` com validação de que exatamente uma das FKs deve estar preenchida.
- `EvidenceUpdate`: `file_name`, `granularity`, `year`, `month`, `notes` (campos editáveis; vínculos e `file_path` não podem ser alterados).

## 5. Indicações de Testes

### 5.1 Integridade Referencial

- Excluir `EmissionRecord` com evidências vinculadas → 409.
- Excluir `LocalIndicator` com evidências vinculadas → 409.

### 5.2 Validação de Vínculo

- Criar evidência sem `emission_record_id` e sem `local_indicator_id` → 422.
- Criar evidência com ambas as FKs preenchidas → 422.

### 5.3 Validação Temporal

- `granularity = "monthly"` sem `month` → 422.
- `granularity = "annual"` com `month` preenchido → 422.
- `month` igual a 0 ou 13 → 422.

### 5.4 Arquivo

- `size` negativo → 422.
- `file_path` duplicado → decidir se rejeita ou permite (recomenda-se unicidade).

### 5.5 Listagens

- Filtrar evidências por `emission_record_id` retorna apenas evidências daquele registro.
- Filtrar por `local_indicator_id` retorna apenas evidências daquela instância.
- Filtrar por `year` e `month` retorna evidências do período correto.

## 6. Critérios de Aceitação

- [ ] É possível anexar uma ou mais evidências a um `EmissionRecord`.
- [ ] É possível anexar uma ou mais evidências a um `LocalIndicator`.
- [ ] Cada evidência obrigatoriamente referencia uma única entidade.
- [ ] A granularidade mensal exige preenchimento do mês.
- [ ] A granularidade anual exige mês nulo.
- [ ] Metadados do arquivo (nome, tipo, tamanho, caminho) são obrigatórios.
- [ ] Uploads sem vínculo ou com vínculo duplo são rejeitados.
- [ ] Exclusão da entidade de origem é bloqueada enquanto houver evidências.

## 7. Dependências

- SDD-000 — Introdução.
- SDD-008 — Indicadores (tabela `local_indicator`).
- SDD-009 — Registros de Consumo e Resultados (tabela `emission_record`).

## 8. Decisões de Design

- **Vínculo polimórfico via FKs nullable:** a evidência referencia `emission_record` ou `local_indicator` por meio de duas colunas nullable e uma constraint `CHECK`, mantendo a modelagem simples e a integridade referencial no banco.
- **`uploaded_by` como string:** o sistema atual não possui autenticação nem tabela de usuários. Quando houver, recomenda-se migrar para uma FK para `user.id`.
- **`file_path` como referência externa:** o banco armazena apenas metadados; o arquivo em si fica em disco, bucket S3 ou storage equivalente.
- **Granularidade explícita:** `granularity` define a semântica de `month`, permitindo evidências anuais (balancetes, relatórios anuais) e mensais (faturas).
- **Não há soft delete:** a exclusão de uma evidência remove o registro do banco. A remoção do arquivo físico no storage deve ser executada de forma consistente pela API.

## 9. Exemplos

### 9.1 Criar evidência mensal vinculada a um registro de emissão

```http
POST /evidences
Content-Type: multipart/form-data

{
  "emission_record_id": 123,
  "file": <arquivo.pdf>,
  "file_name": "fatura_energia_jan_2025.pdf",
  "file_type": "application/pdf",
  "size": 1048576,
  "granularity": "monthly",
  "year": 2025,
  "month": 1,
  "uploaded_by": "maria.silva",
  "notes": "Fatura de energia elétrica referente a janeiro/2025."
}
```

### 9.2 Criar evidência anual vinculada a um indicador

```http
POST /evidences
Content-Type: multipart/form-data

{
  "local_indicator_id": 45,
  "file": <relatorio_anual.xlsx>,
  "file_name": "relatorio_combustao_2024.xlsx",
  "file_type": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
  "size": 2097152,
  "granularity": "annual",
  "year": 2024,
  "uploaded_by": "joao.pereira",
  "notes": "Relatório consolidado de consumo de combustível para a unidade."
}
```

## 10. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Modelagem inicial da tabela `evidence` com vínculo a `EmissionRecord` ou `LocalIndicator`. |
