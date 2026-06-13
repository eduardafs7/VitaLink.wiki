# Teste de API 1: Limite de Familiares Vinculados
> A [RN2](https://github.com/eduardafs7/VitaLink/wiki/3-%E2%80%90-Regras-de-Neg%C3%B3cio) define que cada paciente pode ter no máximo 5 familiares vinculados. O teste verifica se o sistema respeita esse limite.
 
<br> 

## Modelagem — Particionamento de Equivalência
 
**Endpoint:** `POST /patients/:patientId/family-members`

  
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Quantidade válida | Paciente tem menos de 5 familiares vinculados | 201 — Familiar vinculado com sucesso |
| P2 | Quantidade inválida | Paciente já tem 5 familiares vinculados | 422 — Limite de familiares atingido |
 
<br> 

## Casos de Teste
 
**CT01 — Partição P1: Vínculo dentro do limite**
```json
{
  "name": "Lucas Oliveira",
  "cpf": "44455566677",
  "relationship": "Filho"
}
```
Resultado esperado: ` 201 Created`
 
**CT02 — Partição P2: Tentativa de vincular o 6º familiar**
```json
{
  "name": "Familiar Excedente",
  "cpf": "99988877766",
  "relationship": "Sobrinho"
}
```
Resultado esperado: ` 422 Limite de familiares atingido`

 <br> 

<br>

## Documentação da API

**Endpoint:** `POST /patients/:patientId/family-members`

**Descrição:** Vincula um novo familiar autorizado ao perfil de um paciente cadastrado, respeitando o limite máximo de 5 familiares por paciente.

**Headers**  `Content-Type application/json`

**Body**
```json
{
  "name": "string",
  "cpf": "string (11 dígitos)",
  "relationship": "string",
  "email": "string"
}
```

**Respostas**

201 — Familiar vinculado com sucesso
```json
{
  "id": "fam_001",
  "name": "Lucas Oliveira",
  "cpf": "44455566677",
  "relationship": "Filho",
  "email": null,
  "userId": null,
  "linkedAt": "2026-06-12T10:00:00.000Z"
}
```

422 — Limite de familiares atingido
```json
{
  "error": "Limite de familiares atingido"
}
```
<br>

## Implementação no Postman

**CT01:**
1. Abrir o Postman e criar uma nova requisição
2. Selecionar o método **POST** e inserir a URL `http://localhost:3000/patients/pat_maria/family-members`
3. Na aba **Body**, selecionar **raw** e formato **JSON**
4. Inserir os dados do CT01 e clicar em **Send**
5. Verificar se o status retornado é `201 Created`

**CT02:**
1. Repetir o processo do CT01 mais 4 vezes com CPFs diferentes até o paciente atingir 5 familiares vinculados
2. Manter a mesma URL com o paciente **Maria Oliveira** (`pat_maria`)
3. Inserir os dados do CT02 no Body e clicar em **Send**
4. Verificar se o status retornado é `422` com a mensagem de erro correspondente

<br> 

## Ambiente de Testes

Ferramenta: Postman

Ambiente: Local (localhost)

Base URL: `http://localhost:3000`


| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 | 201 — Familiar vinculado com sucesso | 201 — Familiar vinculado com sucesso | ✅ Aprovado |
| CT02 | 422 — Limite de familiares atingido | 422 — Limite de familiares atingido | ✅ Aprovado |

<br> 


**CT01 - Vínculo dentro do limite**
 
<img width="1420" height="785" alt="vinculando familiar" src="https://github.com/user-attachments/assets/e3c61ae4-0894-4339-aabc-10db2f1046d8" />

<br> 


**CT02 - Tentativa de vincular o 6º familiar**

<img width="1434" height="606" alt="erro vincular" src="https://github.com/user-attachments/assets/e7987dda-26ce-4c45-9899-a240f95828ca" />

<br>

## Conclusão

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 2 | 2 | 0 |


Os testes executados apresentaram conformidade com o comportamento esperado do endpoint, sem divergências entre resultado obtido e resultado esperado.

<br>

 