# CT-BVA-02 — Cancelamento com menos de 24h de antecedência
 
| Campo | Conteúdo |
|-------|----------|
| **ID** | CT-BVA-02 |
| **Título** | Tentativa de cancelamento com menos de 24h de antecedência |
| **Tipo** | Controle de Falha |
| **Técnica** | Análise de Valor de Borda (BVA) |
| **Requisito / Regra** | RF06, RN06 |
| **Status** | A executar |
 
---
 
## Análise de Valor de Borda
 
| Valor | Descrição | Resultado Esperado |
|-------|-----------|-------------------|
| `diffHoras > 24` | Acima do limite — dentro do prazo | HTTP 200 — cancelamento realizado |
| `diffHoras = 24` | Exatamente no limite | HTTP 200 — cancelamento realizado |
| `diffHoras < 24` | Abaixo do limite — fora do prazo | HTTP 422 — prazo encerrado |
 
> Este caso de teste cobre o valor **abaixo do limite (< 24h)**.
 
---
 
## Pré-condições
 
- Backend rodando em `http://localhost:3000`
- Consulta `app_cardio_maria` existe no seed com data +5 dias a partir do início do servidor
- ⚠️ Se o CT-BVA-01 foi executado antes, reiniciar o servidor para restaurar o status da consulta
---
 
## Dados de Entrada
 
```json
PATCH /appointments/app_cardio_maria/cancel
 
{
  "userId": "usr_ana",
  "now": "2099-12-31T23:00:00.000Z"
}
```
 
> `now` com data futura (2099) simula que o horário atual já ultrapassou a data da consulta, tornando a diferença negativa — bem abaixo de 24h.
 
---
 
## Passo a Passo
 
1. Reiniciar o backend para garantir que a consulta está com status original.
2. Abrir o Postman e criar uma nova requisição.
3. Selecionar método `PATCH` e inserir a URL `http://localhost:3000/appointments/app_cardio_maria/cancel`.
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
  "error": "Prazo para cancelamento encerrado. Entre em contato com a clínica."
}
```
 
- O status da consulta **não deve ser alterado**.