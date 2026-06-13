# CT-TD-01 — Cadastro de paciente: campos obrigatórios
 
| Campo | Conteúdo |
|-------|----------|
| **ID** | CT-TD-01 |
| **Título** | Cadastro de paciente — combinações de campos obrigatórios |
| **Tipo** | Aceite + Controle de Falha |
| **Técnica** | Tabela de Decisão (TD) |
| **Requisito / Regra** | RF01, RN03 |
| **Status** | A executar |
 
---
 
## Tabela de Decisão
 
O endpoint `POST /patients` exige 4 campos obrigatórios: `name`, `cpf`, `birthDate` e `contact`. Qualquer campo ausente ou vazio deve ser rejeitado.
 
| Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|-------|------|------|------|------|------|
| `name` preenchido | ✅ | ❌ | ✅ | ✅ | ✅ |
| `cpf` preenchido | ✅ | ✅ | ❌ | ✅ | ✅ |
| `birthDate` preenchido | ✅ | ✅ | ✅ | ❌ | ✅ |
| `contact` preenchido | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Resultado esperado** | **201** | **422** | **422** | **422** | **422** |
 
---
 
## Pré-condições
 
- Backend rodando em `http://localhost:3000`
- Endpoint: `POST /patients`
- Header: `Content-Type: application/json`
---
 
## CT01 — Todos os campos preenchidos (Aceite)
 
**Body:**
```json
{
  "name": "Carlos Mendes",
  "cpf": "33344455566",
  "birthDate": "1945-07-20",
  "contact": "(31) 98888-1111"
}
```
**Resultado esperado:** HTTP 201 — paciente criado com sucesso.
 
---
 
## CT02 — Nome ausente (Controle de Falha)
 
**Body:**
```json
{
  "cpf": "33344455566",
  "birthDate": "1945-07-20",
  "contact": "(31) 98888-1111"
}
```
**Resultado esperado:** HTTP 422 — `{ "error": "Nome do paciente é obrigatório" }`
 
---
 
## CT03 — CPF ausente (Controle de Falha)
 
**Body:**
```json
{
  "name": "Carlos Mendes",
  "birthDate": "1945-07-20",
  "contact": "(31) 98888-1111"
}
```
**Resultado esperado:** HTTP 422 — `{ "error": "CPF é obrigatório" }`
 
---
 
## CT04 — Data de nascimento ausente (Controle de Falha)
 
**Body:**
```json
{
  "name": "Carlos Mendes",
  "cpf": "33344455566",
  "contact": "(31) 98888-1111"
}
```
**Resultado esperado:** HTTP 422 — `{ "error": "Data de nascimento é obrigatória" }`
 
---
 
## CT05 — Contato ausente (Controle de Falha)
 
**Body:**
```json
{
  "name": "Carlos Mendes",
  "cpf": "33344455566",
  "birthDate": "1945-07-20"
}
```
**Resultado esperado:** HTTP 422 — `{ "error": "Contato do paciente é obrigatório" }`
 
---
 
## Passo a Passo (para cada CT)
 
1. Abrir o Postman e criar uma nova requisição.
2. Selecionar método `POST` e inserir a URL `http://localhost:3000/patients`.
3. Na aba **Headers**, adicionar `Content-Type: application/json`.
4. Na aba **Body**, selecionar `raw` e formato `JSON`.
5. Inserir o body do CT correspondente.
6. Clicar em **Send**.
7. Verificar o status HTTP e o body da resposta.