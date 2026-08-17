# SDD-119 — RF: Evidências

## Identificação

| Campo | Valor |
|-------|-------|
| ID | SDD-119 |
| Título | RF: Evidências |
| Versão | 1.0 |
| Status | Aprovado |
| Área | Requisitos Funcionais |
| Data | 2026-06-15 |

## 1. Contexto e Motivação

### 1.1 Dor

Os registros de consumo (`EmissionRecord`) e as instâncias operacionais (`LocalIndicator`) representam valores informados ao sistema, mas não há rastreabilidade dos documentos que comprovam esses dados (faturas, notas fiscais, relatórios de medição, planilhas internas, etc.). Além disso, não existe um fluxo controlado de validação desses comprovantes:

- Auditores não conseguem vincular um lançamento ao seu comprovante.
- Múltiplos arquivos acabam perdidos em anexos genéricos fora do sistema.
- Não é possível saber a que período (mês/ano) ou nível de agregação (mensal/anual) uma evidência se refere.
- Não há controle de aprovação ou reprovação das evidências, dificultando o fechamento do período.
- Usuários validadores precisam confrontar dados e comprovantes sem uma interface unificada.

### 1.2 Solução

Criar o requisito funcional de **Evidências**, permitindo o upload de anexos vinculados a `EmissionRecord` ou `LocalIndicator`, com granularidade mensal ou anual, visualização, download e um fluxo de validação com aprovação ou reprovação justificada. A funcionalidade deve respeitar os perfis de acesso definidos no sistema e impedir que um usuário valide evidências de seu próprio envio.

## 2. Comportamento Esperado

### 2.1 Funcionalidades

- **Upload de evidências:** anexar um ou mais arquivos a um `EmissionRecord` ou a um `LocalIndicator`, informando período de referência (ano e, opcionalmente, mês) e granularidade.
- **Visualização:** listar evidências vinculadas a uma entidade, com metadados (nome, tipo, tamanho, enviado por, data de upload, status de validação).
- **Download:** baixar o arquivo original armazenado.
- **Edição de metadados:** alterar nome amigável, notas, granularidade, ano e mês de uma evidência.
- **Exclusão:** remover uma evidência e, de forma consistente, o arquivo no storage.
- **Validação:** aprovar ou reprovar uma evidência, registrando responsável, data e, no caso de reprovação, motivo obrigatório.
- **Alertas:** sinalizar registros ou indicadores sem evidências ou com evidências pendentes/reprovadas.

### 2.2 Regras de Negócio

- Toda evidência deve estar vinculada a **exatamente uma** entidade: `EmissionRecord` **ou** `LocalIndicator`.
- Uma mesma entidade pode possuir **múltiplas evidências**.
- `granularity` é obrigatória e aceita apenas `"monthly"` ou `"annual"`.
- Quando `granularity = "monthly"`, o campo `month` é obrigatório (1–12).
- Quando `granularity = "annual"`, o campo `month` deve ser nulo.
- `year` é obrigatório.
- `file_path`, `file_name`, `file_type` e `size` são obrigatórios.
- `size` representa o tamanho do arquivo em bytes e deve ser maior ou igual a zero.
- Apenas arquivos com tipos/extensões permitidos podem ser enviados (ex.: PDF, imagens, planilhas Office/OpenDocument).
- O tamanho máximo de upload deve ser configurável (padrão sugerido: 20 MB).
- `uploaded_by` é obrigatório e armazenado como texto livre enquanto o sistema não possui autenticação.
- Não é possível alterar o vínculo (`emission_record_id` ou `local_indicator_id`) nem o arquivo (`file_path`) após a criação.
- O usuário que enviou uma evidência **não pode** validá-la.
- A reprovação de uma evidência exige o preenchimento de um motivo.
- Evidências reprovadas devem ser destacadas na interface e podem ser substituídas ou reenviadas.
- A exclusão de uma entidade de origem (`EmissionRecord` ou `LocalIndicator`) deve ser bloqueada enquanto houver evidências vinculadas.

### 2.3 Perfis e Permissões

| Perfil | Upload | Editar Metadados | Excluir | Validar | Visualizar |
|--------|--------|------------------|---------|---------|------------|
| Preenchedor local | Sim, em entidades da sua BU | Sim, apenas as próprias | Sim, apenas as próprias | Não | Sim, das suas BUs |
| Validador local | Não | Não | Não | Sim, em entidades da sua BU | Sim, das suas BUs |
| Administrador local | Sim | Sim | Sim | Sim, exceto próprios envios | Sim, das suas BUs |
| Administrador geral | Sim | Sim | Sim | Sim, exceto próprios envios | Todas |
| Auditor | Não | Não | Não | Não | Todas (somente leitura) |
| Mantenedor de dados acessórios | Sim | Sim | Sim | Sim | Sim |

### 2.4 Fluxos Principais

#### 2.4.1 Upload de evidência em um registro de emissão

1. O usuário acessa o registro de emissão (`EmissionRecord`).
2. Seleciona o arquivo, informa granularidade, ano, mês (se mensal) e notas opcionais.
3. O sistema valida vínculo, granularidade, tamanho e tipo do arquivo.
4. O sistema armazena o arquivo e persiste os metadados em `evidence` com `status = "pending"`.
5. A evidência aparece na listagem do registro.

#### 2.4.2 Upload de evidência em uma instância de indicador

1. O usuário acessa o indicador local (`LocalIndicator`).
2. Seleciona o arquivo e informa o período de referência.
3. O sistema aplica as mesmas regras de validação e armazenamento.
4. A evidência fica disponível para consulta e validação.

#### 2.4.3 Validação de evidência

1. O validador acessa a lista de evidências pendentes ou reprovadas.
2. Visualiza o arquivo (preview ou download).
3. Escolhe **Aprovar** ou **Reprovar**.
4. Em caso de reprovação, informa o motivo obrigatório.
5. O sistema atualiza o status da evidência, registra o validador e a data.
6. Se a entidade de origem possuir tarefa de validação, o status da tarefa pode ser considerado no fechamento do período.

#### 2.4.4 Visualização e download

1. O usuário acessa a listagem de evidências da entidade.
2. Pode filtrar por ano, mês, granularidade, tipo ou status de validação.
3. Pode fazer download do arquivo original.

### 2.5 Fluxos Alternativos

- **Edição de metadados:** usuário com permissão altera nome, notas, granularidade, ano ou mês. O sistema revalida a consistência temporal.
- **Exclusão:** usuário com permissão remove a evidência. O sistema remove o registro e, preferencialmente, o arquivo físico.
- **Reenvio após reprovação:** usuário envia nova evidência ou substitui a existente, mantendo o histórico ou não, conforme decisão de design.

### 2.6 Fluxos de Erro

- Vínculo ausente ou ambíguo (`emission_record_id` e `local_indicator_id` ambos nulos ou ambos preenchidos) → 422.
- `granularity` inválida → 422.
- `granularity = "monthly"` sem `month` → 422.
- `granularity = "annual"` com `month` preenchido → 422.
- `month` fora do intervalo 1–12 → 422.
- Arquivo com tamanho superior ao limite → 413.
- Tipo/extensão de arquivo não permitido → 415.
- Entidade vinculada inexistente → 404.
- Tentativa de validação por usuário que enviou a evidência → 403.
- Reprovação sem motivo → 422.
- Falha de leitura/escrita no storage → 500/503.

## 3. API / Interface

### 3.1 Endpoints

| Endpoint | Descrição |
|----------|-----------|
| `GET /evidences` | Lista evidências com filtros. |
| `GET /evidences/{id}` | Retorna metadados de uma evidência. |
| `POST /evidences` | Cria uma nova evidência (upload de arquivo + metadados). |
| `PUT /evidences/{id}` | Atualiza metadados editáveis (nome, notas, granularidade, ano, mês). |
| `DELETE /evidences/{id}` | Remove a evidência e o arquivo no storage. |
| `GET /evidences/{id}/download` | Retorna o arquivo original para download. |
| `POST /evidences/{id}/approve` | Aprova a evidência. |
| `POST /evidences/{id}/reject` | Reprova a evidência com motivo. |
| `GET /emission-records/{id}/evidences` | Lista evidências de um `EmissionRecord`. |
| `GET /local-indicators/{id}/evidences` | Lista evidências de um `LocalIndicator`. |

- `GET /evidences` aceita filtros por `emission_record_id`, `local_indicator_id`, `year`, `month`, `granularity`, `file_type`, `uploaded_by`, `status`.

### 3.2 Telas

- **Tela de listagem de evidências:** exibe evidências vinculadas a um registro ou indicador, com filtros por período, tipo e status, e ações de download, editar, excluir e validar.
- **Modal de upload:** permite selecionar arquivo, escolher granularidade, preencher ano/mês e adicionar notas.
- **Modal de visualização/preview:** exibe preview do arquivo quando possível (PDF, imagens) ou link para download.
- **Painel de validação de evidências:** apresenta evidências pendentes agrupadas por BU/indicador, com botões de aprovação/reprovação e campo de motivo.
- **Dashboard de alertas:** destaca registros/indicadores sem evidências ou com evidências pendentes/reprovadas.

### 3.3 Schemas

- `EvidenceBase`: `emission_record_id` (opcional), `local_indicator_id` (opcional), `file_name`, `file_type`, `size`, `granularity`, `year`, `month` (opcional), `uploaded_by`, `notes` (opcional).
- `EvidenceCreate`: estende `EvidenceBase` com validação de que exatamente uma das FKs deve estar preenchida e com o arquivo em `multipart/form-data`.
- `EvidenceUpdate`: `file_name`, `granularity`, `year`, `month`, `notes` (campos editáveis; vínculos e arquivo não podem ser alterados).
- `EvidenceResponse`: `EvidenceBase` + `id`, `file_path`, `status`, `validated_by`, `validated_at`, `rejection_reason`, `created_at`.
- `EvidenceReject`: `rejection_reason` (obrigatório).

### 3.4 Estados de Validação

| Status | Descrição |
|--------|-----------|
| `pending` | Evidência enviada, aguardando validação. |
| `approved` | Evidência aprovada pelo validador. |
| `rejected` | Evidência reprovada; aguarda correção/reenvio. |

## 4. Indicações de Testes

### 4.1 Upload

- Upload válido vinculado a `EmissionRecord` mensal e anual.
- Upload válido vinculado a `LocalIndicator` mensal e anual.
- Upload sem vínculo → 422.
- Upload com ambas as FKs preenchidas → 422.
- Upload com arquivo acima do limite → 413.
- Upload com extensão não permitida → 415.
- Upload com `granularity` inválida ou inconsistente com `month` → 422.

### 4.2 Visualização e Download

- Listagem com filtros retorna apenas evidências correspondentes.
- Download retorna o arquivo original corretamente.
- Download de evidência inexistente → 404.

### 4.3 Validação

- Aprovação de evidência pendente por validador autorizado.
- Reprovação sem motivo → 422.
- Reprovação com motivo e posterior reenvio.
- Tentativa de validação por usuário que enviou a evidência → 403.
- Tentativa de validação por usuário sem permissão → 403.

### 4.4 Permissões

- Preenchedor não valida.
- Validador não faz upload.
- Administrador não valida evidência de próprio envio.
- Auditor apenas visualiza.

### 4.5 Integridade e Alertas

- Exclusão de `EmissionRecord` ou `LocalIndicator` com evidências → bloqueada (409).
- Registro/indicador sem evidências aparece no alerta de ausência.
- Registro/indicador com evidência reprovada aparece no alerta de aprovação pendente.

## 5. Critérios de Aceitação

- [ ] É possível anexar uma ou mais evidências a um `EmissionRecord`.
- [ ] É possível anexar uma ou mais evidências a um `LocalIndicator`.
- [ ] Cada evidência obrigatoriamente referencia uma única entidade.
- [ ] A granularidade mensal exige preenchimento do mês.
- [ ] A granularidade anual exige mês nulo.
- [ ] Metadados do arquivo (nome, tipo, tamanho, caminho) são obrigatórios.
- [ ] Uploads sem vínculo ou com vínculo duplo são rejeitados.
- [ ] Arquivos fora do tamanho ou tipo permitido são rejeitados.
- [ ] É possível visualizar e baixar evidências vinculadas.
- [ ] É possível aprovar ou reprovar evidências, com registro de responsável e data.
- [ ] Reprovação exige motivo obrigatório.
- [ ] Quem enviou uma evidência não pode validá-la.
- [ ] Exclusão da entidade de origem é bloqueada enquanto houver evidências.
- [ ] Alertas indicam ausência de evidências ou aprovações pendentes.

## 6. Dependências

- [SDD-000 — Introdução](./SDD-000-introducao.md).
- [SDD-014 — Modelagem de Evidências](./SDD-014-modelagem-evidencias.md).
- [SDD-008 — Modelagem de Indicadores](./SDD-008-modelagem-indicadores.md) (tabela `local_indicator`).
- [SDD-009 — Modelagem de Registros e Resultados](./SDD-009-modelagem-registros-resultados.md) (tabela `emission_record`).
- [SDD-012 — Modelagem de Associações Usuário-BU-LocalIndicator](./SDD-012-modelagem-associacoes-usuario-bu-indicator2.md) (permissões por BU).
- [SDD-013 — Modelagem de Tarefas de Preenchimento e Validação](./SDD-013-modelagem-tarefas-preenchimento-validacao.md) (workflow de validação).

## 7. Decisões de Design

- **Modelo de validação na própria entidade `evidence`:** o status de aprovação, responsável, data e motivo de reprovação são armazenados na tabela `evidence`, evitando join adicional no fluxo principal. Recomenda-se evoluir para uma tabela histórica (`evidence_validation_history`) se for necessário auditar múltiplos ciclos de aprovação/reprovação.
- **`uploaded_by` como string:** o sistema atual não possui autenticação nem tabela de usuários. Quando houver, recomenda-se migrar para uma FK para `user.id`.
- **Armazenamento externo:** o banco armazena apenas metadados; o arquivo em si fica em disco local, bucket S3 ou storage equivalente.
- **Granularidade explícita:** `granularity` define a semântica de `month`, permitindo evidências anuais (balancetes, relatórios anuais) e mensais (faturas).
- **Não há soft delete:** a exclusão de uma evidência remove o registro do banco. A remoção do arquivo físico no storage deve ser executada de forma atômica pela API.
- **Auto-validação proibida:** reforça a segregação de funções entre preenchedor e validador, exigida pela governança do inventário.
- **Tipos e tamanho de arquivo configuráveis:** permite ajustar as regras de upload sem alteração de código.

## 8. Exemplos

### 8.1 Criar evidência mensal vinculada a um registro de emissão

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

### 8.2 Criar evidência anual vinculada a um indicador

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

### 8.3 Aprovar uma evidência

```http
POST /evidences/789/approve
```

Resposta:
```json
{
  "id": 789,
  "status": "approved",
  "validated_by": "ana.validadora",
  "validated_at": "2026-06-15T14:30:00Z"
}
```

### 8.4 Reprovar uma evidência

```http
POST /evidences/789/reject
Content-Type: application/json

{
  "rejection_reason": "O arquivo está ilegível e não permite conferir o valor do consumo."
}
```

Resposta:
```json
{
  "id": 789,
  "status": "rejected",
  "validated_by": "ana.validadora",
  "validated_at": "2026-06-15T14:35:00Z",
  "rejection_reason": "O arquivo está ilegível e não permite conferir o valor do consumo."
}
```

### 8.5 Download de evidência

```http
GET /evidences/789/download
```

Resposta: arquivo binário com `Content-Disposition: attachment; filename="fatura_energia_jan_2025.pdf"`.

## 9. Histórico de Revisões

| Versão | Data | Descrição |
|--------|------|-----------|
| 1.0 | 2026-06-15 | Requisito funcional inicial de evidências: upload, visualização, download, validação e permissões. |
