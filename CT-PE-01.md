# CT-PE-01 — Cadastro de paciente com dados válidos
 
| Campo | Conteúdo |
|-------|----------|
| **ID** | CT-PE-01 |
| **Título** | Cadastro de paciente com dados válidos |
| **Tipo** | Teste de Aceite |
| **Técnica** | Particionamento de Equivalência (PE) |
| **Requisito / Regra** | RF01, RN03 |
| **Status** | A executar |
 
---
 
## Partições de Equivalência
 
| Partição | Descrição | Resultado Esperado |
|----------|-----------|-------------------|
| P1 — Dados válidos | Todos os campos preenchidos corretamente | HTTP 201 — paciente cadastrado |
| P2 — CPF inválido | CPF com número de dígitos diferente de 11 | HTTP 422 — "CPF inválido" |
| P3 — CPF duplicado | CPF já cadastrado para outro paciente | HTTP 422 — "CPF já cadastrado" |
 
> Este caso de teste cobre a **Partição P1**.
 
---
 
## Pré-condições
 
- Backend rodando em `http://localhost:3000`
- Nenhum paciente com CPF `33344455566` cadastrado (reiniciar servidor restaura o seed)
---
 
## Dados de Entrada
 
```json
POST /patients
 
{
  "name": "Carlos Mendes",
  "cpf": "33344455566",
  "birthDate": "1945-07-20",
  "contact": "(31) 98888-1111"
}
```
 
---
 
## Passo a Passo
 
1. Abrir o Postman e criar uma nova requisição.
2. Selecionar método `POST` e inserir a URL `http://localhost:3000/patients`.
3. Na aba **Headers**, adicionar `Content-Type: application/json`.
4. Na aba **Body**, selecionar `raw` e formato `JSON`.
5. Inserir os dados de entrada acima.
6. Clicar em **Send**.
7. Verificar o status HTTP e o body da resposta.
---
 
## Resultado Esperado
 
- Status HTTP: **201 Created**
- Body contendo os dados do paciente criado, incluindo o `id` gerado
```json
{
  "id": "pat_1",
  "name": "Carlos Mendes",
  "cpf": "33344455566",
  "birthDate": "1945-07-20T00:00:00.000Z",
  "contact": "(31) 98888-1111",
  "familyMembers": [],
  "appointments": [],
  "exams": [],
  "actionLogs": []
}
```