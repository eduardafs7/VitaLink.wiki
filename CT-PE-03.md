# CT-PE-03 — Vínculo de familiar dentro do limite
 
| Campo | Conteúdo |
|-------|----------|
| **ID** | CT-PE-03 |
| **Título** | Vínculo de familiar dentro do limite (RN02) |
| **Tipo** | Teste de Aceite |
| **Técnica** | Particionamento de Equivalência (PE) |
| **Requisito / Regra** | RF02, RN02 |
| **Status** | A executar |
 
---
 
## Partições de Equivalência
 
| Partição | Descrição | Resultado Esperado |
|----------|-----------|-------------------|
| P1 — Dentro do limite | Paciente tem menos de 5 familiares | HTTP 201 — familiar vinculado |
| P2 — Limite atingido | Paciente já tem 5 familiares | HTTP 422 — "Limite de familiares atingido" |
 
> Este caso de teste cobre a **Partição P1**.
 
---
 
## Pré-condições
 
- Backend rodando em `http://localhost:3000`
- Paciente `pat_maria` existe no seed com **1 familiar** vinculado (`fam_ana`)
---
 
## Dados de Entrada
 
```json
POST /patients/pat_maria/family-members
 
{
  "name": "Lucas Oliveira",
  "cpf": "44455566677",
  "relationship": "Filho",
  "email": "lucas@example.com"
}
```
 
---
 
## Passo a Passo
 
1. Abrir o Postman e criar uma nova requisição.
2. Selecionar método `POST` e inserir a URL `http://localhost:3000/patients/pat_maria/family-members`.
3. Na aba **Headers**, adicionar `Content-Type: application/json`.
4. Na aba **Body**, selecionar `raw` e formato `JSON`.
5. Inserir os dados de entrada acima.
6. Clicar em **Send**.
7. Verificar que o status é 201 e o familiar aparece no body da resposta.
---
 
## Resultado Esperado
 
- Status HTTP: **201 Created**
- Body com os dados do familiar criado:
```json
{
  "id": "fam_1",
  "name": "Lucas Oliveira",
  "cpf": "44455566677",
  "relationship": "Filho",
  "email": "lucas@example.com"
}
```