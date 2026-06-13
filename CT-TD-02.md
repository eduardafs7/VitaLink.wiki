# CT-TD-02 — Vínculo de familiar: campos obrigatórios
 
| Campo | Conteúdo |
|-------|----------|
| **ID** | CT-TD-02 |
| **Título** | Vínculo de familiar — combinações de campos obrigatórios |
| **Tipo** | Aceite + Controle de Falha |
| **Técnica** | Tabela de Decisão (TD) |
| **Requisito / Regra** | RF02, RN01, RN02 |
| **Status** | A executar |
 
---
 
## Tabela de Decisão
 
O endpoint `POST /patients/:patientId/family-members` exige 3 campos obrigatórios: `name`, `cpf` e `relationship`. O campo `email` é opcional.
 
| Regra | CT01 | CT02 | CT03 | CT04 |
|-------|------|------|------|------|
| `name` preenchido | ✅ | ❌ | ✅ | ✅ |
| `cpf` preenchido | ✅ | ✅ | ❌ | ✅ |
| `relationship` preenchido | ✅ | ✅ | ✅ | ❌ |
| **Resultado esperado** | **201** | **422** | **422** | **422** |
 
---
 
## Pré-condições
 
- Backend rodando em `http://localhost:3000`
- Paciente `pat_maria` existe no seed com menos de 5 familiares
- Endpoint: `POST /patients/pat_maria/family-members`
- Header: `Content-Type: application/json`
---
 
## CT01 — Todos os campos obrigatórios preenchidos (Aceite)
 
**Body:**
```json
{
  "name": "Lucas Oliveira",
  "cpf": "44455566677",
  "relationship": "Filho"
}
```
**Resultado esperado:** HTTP 201 — familiar vinculado com sucesso.
 
---
 
## CT02 — Nome ausente (Controle de Falha)
 
**Body:**
```json
{
  "cpf": "44455566677",
  "relationship": "Filho"
}
```
**Resultado esperado:** HTTP 422 — `{ "error": "Nome do familiar é obrigatório" }`
 
---
 
## CT03 — CPF ausente (Controle de Falha)
 
**Body:**
```json
{
  "name": "Lucas Oliveira",
  "relationship": "Filho"
}
```
**Resultado esperado:** HTTP 422 — `{ "error": "CPF é obrigatório" }`
 
---
 
## CT04 — Parentesco ausente (Controle de Falha)
 
**Body:**
```json
{
  "name": "Lucas Oliveira",
  "cpf": "44455566677"
}
```
**Resultado esperado:** HTTP 422 — `{ "error": "Grau de parentesco é obrigatório" }`
 
---
 
## Passo a Passo (para cada CT)
 
1. Abrir o Postman e criar uma nova requisição.
2. Selecionar método `POST` e inserir a URL `http://localhost:3000/patients/pat_maria/family-members`.
3. Na aba **Headers**, adicionar `Content-Type: application/json`.
4. Na aba **Body**, selecionar `raw` e formato `JSON`.
5. Inserir o body do CT correspondente.
6. Clicar em **Send**.
7. Verificar o status HTTP e o body da resposta.