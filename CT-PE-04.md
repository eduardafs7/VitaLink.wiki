# CT-PE-04 — Vínculo de familiar acima do limite
 
| Campo | Conteúdo |
|-------|----------|
| **ID** | CT-PE-04 |
| **Título** | Tentativa de vincular o 6º familiar (violação RN02) |
| **Tipo** | Controle de Falha |
| **Técnica** | Particionamento de Equivalência (PE) |
| **Requisito / Regra** | RF02, RN02 |
| **Status** | A executar |
 
---
 
## Partições de Equivalência
 
| Partição | Descrição | Resultado Esperado |
|----------|-----------|-------------------|
| P1 — Dentro do limite | Paciente tem menos de 5 familiares | HTTP 201 — familiar vinculado |
| P2 — Limite atingido | Paciente já tem 5 familiares | HTTP 422 — "Limite de familiares atingido" |
 
> Este caso de teste cobre a **Partição P2**.
 
---
 
## Pré-condições
 
- Backend rodando em `http://localhost:3000`
- Paciente `pat_maria` deve ter exatamente **5 familiares** vinculados
Para preparar a pré-condição, executar o CT-PE-03 mais 3 vezes com CPFs diferentes (o seed já tem 1 familiar, CT-PE-03 adiciona o 2º; repetir para chegar ao 5º):
 
```json
{ "name": "Familiar 3", "cpf": "11100011100", "relationship": "Sobrinho" }
{ "name": "Familiar 4", "cpf": "22200022200", "relationship": "Neto" }
{ "name": "Familiar 5", "cpf": "33300033300", "relationship": "Irmã" }
```
 
---
 
## Dados de Entrada
 
```json
POST /patients/pat_maria/family-members
 
{
  "name": "Familiar Excedente",
  "cpf": "99988877766",
  "relationship": "Primo"
}
```
 
---
 
## Passo a Passo
 
1. Garantir que `pat_maria` já possui 5 familiares (ver pré-condições acima).
2. Abrir o Postman e criar uma nova requisição.
3. Selecionar método `POST` e inserir a URL `http://localhost:3000/patients/pat_maria/family-members`.
4. Na aba **Headers**, adicionar `Content-Type: application/json`.
5. Na aba **Body**, selecionar `raw` e formato `JSON`.
6. Inserir os dados de entrada acima.
7. Clicar em **Send**.
8. Verificar que o status é 422 e a mensagem de erro está correta.
---
 
## Resultado Esperado
 
- Status HTTP: **422 Unprocessable Entity**
- Body com mensagem de erro:
```json
{
  "error": "Limite de familiares atingido"
}
```
 
- Nenhum novo familiar deve ser criado.