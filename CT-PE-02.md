# CT-PE-02 — Cadastro de paciente com CPF duplicado
 
| Campo | Conteúdo |
|-------|----------|
| **ID** | CT-PE-02 |
| **Título** | Cadastro de paciente com CPF duplicado |
| **Tipo** | Controle de Falha |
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
 
> Este caso de teste cobre a **Partição P3**.
 
---
 
## Pré-condições
 
- Backend rodando em `http://localhost:3000`
- O CPF `12345678901` já existe no sistema (paciente Maria Oliveira, presente no seed)
---
 
## Dados de Entrada
 
```json
POST /patients
 
{
  "name": "Outro Paciente",
  "cpf": "12345678901",
  "birthDate": "1950-01-01",
  "contact": "(11) 91111-2222"
}
```
 
---
 
## Passo a Passo
 
1. Abrir o Postman e criar uma nova requisição.
2. Selecionar método `POST` e inserir a URL `http://localhost:3000/patients`.
3. Na aba **Headers**, adicionar `Content-Type: application/json`.
4. Na aba **Body**, selecionar `raw` e formato `JSON`.
5. Inserir os dados de entrada acima (CPF `12345678901` já pertence à Maria Oliveira no seed).
6. Clicar em **Send**.
7. Verificar o status HTTP e a mensagem de erro retornada.
---
 
## Resultado Esperado
 
- Status HTTP: **422 Unprocessable Entity**
- Body com mensagem de erro:
```json
{
  "error": "CPF já cadastrado"
}
```
 
- Nenhum novo paciente deve ser criado no sistema.