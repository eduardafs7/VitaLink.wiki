# CT-BVA-01 — Cancelamento com mais de 24h de antecedência
 
| Campo | Conteúdo |
|-------|----------|
| **ID** | CT-BVA-01 |
| **Título** | Cancelamento de consulta com mais de 24h de antecedência |
| **Tipo** | Teste de Aceite |
| **Técnica** | Análise de Valor de Borda (BVA) |
| **Requisito / Regra** | RF06, RN06, RN07 |
| **Status** | A executar |
 
---
 
## Análise de Valor de Borda
 
A regra RN06 define o limite em **24 horas** antes da consulta. Os valores de borda são:
 
| Valor | Descrição | Resultado Esperado |
|-------|-----------|-------------------|
| `diffHoras > 24` | Acima do limite — dentro do prazo | HTTP 200 — cancelamento realizado |
| `diffHoras = 24` | Exatamente no limite | HTTP 200 — cancelamento realizado |
| `diffHoras < 24` | Abaixo do limite — fora do prazo | HTTP 422 — prazo encerrado |
 
> Este caso de teste cobre o valor **acima do limite (> 24h)**.
 
O campo `now` no body permite simular a data/hora atual para fins de teste, sem depender do horário real da máquina.
 
---
 
## Pré-condições
 
- Backend rodando em `http://localhost:3000`
- Consulta `app_cardio_maria` existe no seed com status `CONFIRMED` e data futura (+5 dias)
---
 
## Dados de Entrada
 
```json
PATCH /appointments/app_cardio_maria/cancel
 
{
  "userId": "usr_ana",
  "now": "2025-01-01T08:00:00.000Z"
}
```
 
> `now` com data passada garante que a diferença entre a data da consulta (5 dias no futuro) e o `now` seja muito maior que 24h.
 
---
 
## Passo a Passo
 
1. Abrir o Postman e criar uma nova requisição.
2. Selecionar método `PATCH` e inserir a URL `http://localhost:3000/appointments/app_cardio_maria/cancel`.
3. Na aba **Headers**, adicionar `Content-Type: application/json`.
4. Na aba **Body**, selecionar `raw` e formato `JSON`.
5. Inserir os dados de entrada acima.
6. Clicar em **Send**.
7. Verificar que o status é 200 e que o campo `status` no body retornou `"cancelled"`.
---
 
## Resultado Esperado
 
- Status HTTP: **200 OK**
- Body com os dados da consulta atualizada:
```json
{
  "id": "app_cardio_maria",
  "patientId": "pat_maria",
  "specialty": "Cardiologia",
  "doctorName": "Dra. Helena Costa",
  "status": "cancelled",
  "cancelledByUserId": "usr_ana",
  "cancelledAt": "2025-01-01T08:00:00.000Z"
}
```