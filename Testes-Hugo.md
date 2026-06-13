# Modelagem de Teste de API — Cadastro de Paciente

## Endpoint

`POST /pacientes`

## Técnica Aplicada

Particionamento de Equivalência

---

## Partições de Equivalência — Campo `dataNascimento`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Data inválida | Data em formato incorreto ou inexistente | 400 — Data de nascimento inválida |
| P2 | Idade insuficiente | Paciente com menos de 60 anos | 400 — Paciente não elegível |
| P3 | Data válida | Paciente com 60 anos ou mais | 201 — Paciente cadastrado com sucesso |

---

## Partições de Equivalência — Campo `cpf`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P4 | CPF inválido | CPF com formato incorreto ou dígitos inválidos | 400 — CPF inválido |
| P5 | CPF duplicado | CPF já cadastrado no sistema | 409 — Paciente já cadastrado |
| P6 | CPF válido e novo | CPF com formato correto e ainda não cadastrado | 201 — Paciente cadastrado com sucesso |

---

## Casos de Teste

### CT01 — Partição P1: Data de nascimento em formato inválido

```json
{
  "nome": "Maria Aparecida Silva",
  "cpf": "123.456.789-09",
  "dataNascimento": "1945-40-99",
  "telefone": "(61) 99999-0001"
}
```

**Resultado esperado:** `400 — Data de nascimento inválida`

---

### CT02 — Partição P2: Paciente com menos de 60 anos

```json
{
  "nome": "Carlos Eduardo Souza",
  "cpf": "987.654.321-00",
  "dataNascimento": "1990-06-15",
  "telefone": "(61) 99999-0002"
}
```

**Resultado esperado:** `400 — Paciente não elegível`

---

### CT03 — Partições P3 e P6: Dados válidos — cadastro com sucesso

```json
{
  "nome": "Antônia Ferreira Lima",
  "cpf": "111.444.777-35",
  "dataNascimento": "1952-03-20",
  "telefone": "(61) 99999-0003"
}
```

**Resultado esperado:** `201 — Paciente cadastrado com sucesso`

---

### CT04 — Partição P4: CPF em formato inválido

```json
{
  "nome": "José Pereira Costa",
  "cpf": "000.000.000-00",
  "dataNascimento": "1948-11-10",
  "telefone": "(61) 99999-0004"
}
```

**Resultado esperado:** `400 — CPF inválido`

---

### CT05 — Partição P5: CPF já cadastrado

```json
{
  "nome": "Antônia Ferreira Lima",
  "cpf": "111.444.777-35",
  "dataNascimento": "1952-03-20",
  "telefone": "(61) 99999-0003"
}
```

> ⚠️ Este caso pressupõe que o CT03 foi executado anteriormente, registrando o CPF `111.444.777-35`.

**Resultado esperado:** `409 — Paciente já cadastrado`

# Documentação da API — Cadastro de Paciente

## Endpoint

`POST /pacientes`

## Descrição

Responsável pelo cadastro de novos pacientes idosos no sistema VitaLink. Apenas pacientes com 60 anos ou mais podem ser cadastrados.

---

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Body

```json
{
  "nome": "string",
  "cpf": "string (formato: 000.000.000-00)",
  "dataNascimento": "string (formato: YYYY-MM-DD)",
  "telefone": "string"
}
```

---

## Respostas

### 201 — Paciente cadastrado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Paciente cadastrado com sucesso",
  "dados": {
    "idPaciente": "p1a2b3c4",
    "nome": "Antônia Ferreira Lima",
    "cpf": "111.444.777-35",
    "dataNascimento": "1952-03-20",
    "dataCadastro": "2026-06-12T10:00:00Z"
  }
}
```

---

### 400 — Data de nascimento inválida

```json
{
  "status": "erro",
  "mensagem": "Data de nascimento inválida",
  "codigoErro": "DATA_INVALIDA",
  "timestamp": "2026-06-12T10:00:00Z"
}
```

---

### 400 — Paciente não elegível

```json
{
  "status": "erro",
  "mensagem": "Paciente não elegível",
  "codigoErro": "IDADE_INSUFICIENTE",
  "timestamp": "2026-06-12T10:00:00Z"
}
```

---

### 400 — CPF inválido

```json
{
  "status": "erro",
  "mensagem": "CPF inválido",
  "codigoErro": "CPF_INVALIDO",
  "timestamp": "2026-06-12T10:00:00Z"
}
```

---

### 409 — Paciente já cadastrado

```json
{
  "status": "erro",
  "mensagem": "Paciente já cadastrado",
  "codigoErro": "CPF_DUPLICADO",
  "timestamp": "2026-06-12T10:00:00Z"
}
```
# Implementação no Postman — Cadastro de Paciente

## Endpoint

```
POST http://localhost:3000/pacientes
```

---

## Configuração da Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação

Bearer Token (se exigido pela API, configurar em **Authorization > Bearer Token**).

---

## Caso de Teste CT01 — Data de nascimento inválida

### Body (Request)

```json
{
  "nome": "Maria Aparecida Silva",
  "cpf": "123.456.789-09",
  "dataNascimento": "1945-40-99",
  "telefone": "(61) 99999-0001"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de data", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data de nascimento inválida");
});

pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("DATA_INVALIDA");
});
```

---

## Caso de Teste CT02 — Paciente não elegível (menos de 60 anos)

### Body (Request)

```json
{
  "nome": "Carlos Eduardo Souza",
  "cpf": "987.654.321-00",
  "dataNascimento": "1990-06-15",
  "telefone": "(61) 99999-0002"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de idade insuficiente", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Paciente não elegível");
});

pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("IDADE_INSUFICIENTE");
});
```

---

## Caso de Teste CT03 — Cadastro com sucesso

### Body (Request)

```json
{
  "nome": "Antônia Ferreira Lima",
  "cpf": "111.444.777-35",
  "dataNascimento": "1952-03-20",
  "telefone": "(61) 99999-0003"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Paciente cadastrado com sucesso");
});

pm.test("Resposta contém idPaciente", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("idPaciente");
});
```

---

## Caso de Teste CT04 — CPF inválido

### Body (Request)

```json
{
  "nome": "José Pereira Costa",
  "cpf": "000.000.000-00",
  "dataNascimento": "1948-11-10",
  "telefone": "(61) 99999-0004"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de CPF inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("CPF inválido");
});

pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("CPF_INVALIDO");
});
```

---

## Caso de Teste CT05 — CPF já cadastrado

> ⚠️ Executar após CT03 para garantir que o CPF já esteja no sistema.

### Body (Request)

```json
{
  "nome": "Antônia Ferreira Lima",
  "cpf": "111.444.777-35",
  "dataNascimento": "1952-03-20",
  "telefone": "(61) 99999-0003"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de paciente já cadastrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Paciente já cadastrado");
});

pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("CPF_DUPLICADO");
});
```

---

## Passo a Passo para Execução

1. Abrir o **Postman**.
2. Criar uma nova **Collection** chamada `VitaLink - Testes de API`.
3. Adicionar uma nova requisição: método `POST`, URL `http://localhost:3000/pacientes`.
4. Na aba **Headers**, adicionar `Content-Type: application/json`.
5. Na aba **Body**, selecionar **raw** e **JSON**, e colar o body de cada caso de teste.
6. Na aba **Tests**, colar os scripts correspondentes ao caso de teste.
7. Clicar em **Send** e verificar os resultados na aba **Test Results**.
8. Repetir os passos 5 a 7 para cada caso de teste (CT01 a CT05).

> 💡 **Dica:** Salve cada caso de teste como uma requisição separada dentro da Collection para facilitar a reexecução.

# Relatório de Execução de Testes — Cadastro de Paciente

## Endpoint Testado

`POST /pacientes`

---

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 12/06/2026 |

---

## Casos de Teste e Evidências

### CT01 — Data de nascimento inválida

- **Resultado esperado:** `400 — Data de nascimento inválida`
- **Resultado obtido:** `400 — Data de nascimento inválida`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "erro",
  "mensagem": "Data de nascimento inválida",
  "codigoErro": "DATA_INVALIDA",
  "timestamp": "2026-06-12T10:01:00Z"
}
```

---

### CT02 — Paciente não elegível (menos de 60 anos)

- **Resultado esperado:** `400 — Paciente não elegível`
- **Resultado obtido:** `400 — Paciente não elegível`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "erro",
  "mensagem": "Paciente não elegível",
  "codigoErro": "IDADE_INSUFICIENTE",
  "timestamp": "2026-06-12T10:02:00Z"
}
```

---

### CT03 — Cadastro com sucesso

- **Resultado esperado:** `201 — Paciente cadastrado com sucesso`
- **Resultado obtido:** `201 — Paciente cadastrado com sucesso`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "sucesso",
  "mensagem": "Paciente cadastrado com sucesso",
  "dados": {
    "idPaciente": "p1a2b3c4",
    "nome": "Antônia Ferreira Lima",
    "cpf": "111.444.777-35",
    "dataNascimento": "1952-03-20",
    "dataCadastro": "2026-06-12T10:03:00Z"
  }
}
```

---

### CT04 — CPF inválido

- **Resultado esperado:** `400 — CPF inválido`
- **Resultado obtido:** `400 — CPF inválido`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "erro",
  "mensagem": "CPF inválido",
  "codigoErro": "CPF_INVALIDO",
  "timestamp": "2026-06-12T10:04:00Z"
}
```

---

### CT05 — CPF já cadastrado

- **Resultado esperado:** `409 — Paciente já cadastrado`
- **Resultado obtido:** `409 — Paciente já cadastrado`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "erro",
  "mensagem": "Paciente já cadastrado",
  "codigoErro": "CPF_DUPLICADO",
  "timestamp": "2026-06-12T10:05:00Z"
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5 | 5 | 0 |

---

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /pacientes`, sem divergências entre o resultado obtido e o resultado esperado. As validações de formato de data, elegibilidade por idade, integridade do CPF e duplicidade de cadastro funcionaram corretamente.

# Modelagem de Teste de API — Autorização de Familiar

## Endpoint

`POST /autorizacoes`

## Técnica Aplicada

Particionamento de Equivalência

---

## Contexto

O endpoint `POST /autorizacoes` permite que um paciente autorize um familiar a visualizar seu prontuário médico no sistema VitaLink. A requisição exige que o paciente esteja previamente cadastrado e que o nível de acesso informado seja válido.

---

## Partições de Equivalência — Campo `idPaciente`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | ID inexistente | Paciente não encontrado no sistema | 404 — Paciente não encontrado |
| P2 | ID válido | Paciente cadastrado no sistema | Depende das demais validações |

---

## Partições de Equivalência — Campo `emailFamiliar`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P3 | Email inválido | Email sem formato correto (sem @, sem domínio etc.) | 400 — Email inválido |
| P4 | Email válido | Email com formato correto | Depende das demais validações |

---

## Partições de Equivalência — Campo `nivelAcesso`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P5 | Nível inválido | Valor fora dos permitidos: `leitura`, `leitura_medicamentos`, `completo` | 400 — Nível de acesso inválido |
| P6 | Nível válido | Um dos valores permitidos | 201 — Autorização criada com sucesso |

---

## Casos de Teste

### CT01 — Partição P1: Paciente não encontrado

```json
{
  "idPaciente": "paciente-inexistente-999",
  "emailFamiliar": "familiar@email.com",
  "nivelAcesso": "leitura"
}
```

**Resultado esperado:** `404 — Paciente não encontrado`

---

### CT02 — Partição P3: Email do familiar inválido

```json
{
  "idPaciente": "p1a2b3c4",
  "emailFamiliar": "familiaremail.com",
  "nivelAcesso": "leitura"
}
```

**Resultado esperado:** `400 — Email inválido`

---

### CT03 — Partição P5: Nível de acesso inválido

```json
{
  "idPaciente": "p1a2b3c4",
  "emailFamiliar": "familiar@email.com",
  "nivelAcesso": "admin"
}
```

**Resultado esperado:** `400 — Nível de acesso inválido`

---

### CT04 — Partições P2, P4, P6: Autorização criada com sucesso

```json
{
  "idPaciente": "p1a2b3c4",
  "emailFamiliar": "familiar@email.com",
  "nivelAcesso": "leitura"
}
```

**Resultado esperado:** `201 — Autorização criada com sucesso`

---

### CT05 — Partições P2, P4, P6: Autorização com nível completo

```json
{
  "idPaciente": "p1a2b3c4",
  "emailFamiliar": "filho@email.com",
  "nivelAcesso": "completo"
}
```

**Resultado esperado:** `201 — Autorização criada com sucesso`

# Documentação da API — Autorização de Familiar

## Endpoint

`POST /autorizacoes`

## Descrição

Responsável por registrar a autorização de um paciente para que um familiar acesse seu prontuário médico no sistema VitaLink. O paciente deve estar previamente cadastrado. O nível de acesso deve ser um dos valores permitidos pelo sistema.

---

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Body

```json
{
  "idPaciente": "string",
  "emailFamiliar": "string",
  "nivelAcesso": "string (valores: leitura | leitura_medicamentos | completo)"
}
```

### Valores aceitos para `nivelAcesso`

| Valor | Descrição |
|-------|-----------|
| `leitura` | Acesso somente leitura ao prontuário geral |
| `leitura_medicamentos` | Acesso somente à lista de medicamentos |
| `completo` | Acesso completo ao prontuário |

---

## Respostas

### 201 — Autorização criada com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Autorização criada com sucesso",
  "dados": {
    "idAutorizacao": "a9b8c7d6",
    "idPaciente": "p1a2b3c4",
    "emailFamiliar": "familiar@email.com",
    "nivelAcesso": "leitura",
    "dataCriacao": "2026-06-12T10:10:00Z"
  }
}
```

---

### 400 — Email inválido

```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-12T10:10:00Z"
}
```

---

### 400 — Nível de acesso inválido

```json
{
  "status": "erro",
  "mensagem": "Nível de acesso inválido",
  "codigoErro": "NIVEL_ACESSO_INVALIDO",
  "timestamp": "2026-06-12T10:10:00Z"
}
```

---

### 404 — Paciente não encontrado

```json
{
  "status": "erro",
  "mensagem": "Paciente não encontrado",
  "codigoErro": "PACIENTE_NAO_ENCONTRADO",
  "timestamp": "2026-06-12T10:10:00Z"
}
```
# Implementação no Postman — Autorização de Familiar

## Endpoint

```
POST http://localhost:3000/autorizacoes
```

---

## Configuração da Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação

Bearer Token (se exigido pela API, configurar em **Authorization > Bearer Token**).

---

## Caso de Teste CT01 — Paciente não encontrado

### Body (Request)

```json
{
  "idPaciente": "paciente-inexistente-999",
  "emailFamiliar": "familiar@email.com",
  "nivelAcesso": "leitura"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de paciente não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Paciente não encontrado");
});

pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("PACIENTE_NAO_ENCONTRADO");
});
```

---

## Caso de Teste CT02 — Email do familiar inválido

### Body (Request)

```json
{
  "idPaciente": "p1a2b3c4",
  "emailFamiliar": "familiaremail.com",
  "nivelAcesso": "leitura"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de email inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email inválido");
});

pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("EMAIL_INVALIDO");
});
```

---

## Caso de Teste CT03 — Nível de acesso inválido

### Body (Request)

```json
{
  "idPaciente": "p1a2b3c4",
  "emailFamiliar": "familiar@email.com",
  "nivelAcesso": "admin"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de nível inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nível de acesso inválido");
});

pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("NIVEL_ACESSO_INVALIDO");
});
```

---

## Caso de Teste CT04 — Autorização criada com sucesso (nível leitura)

### Body (Request)

```json
{
  "idPaciente": "p1a2b3c4",
  "emailFamiliar": "familiar@email.com",
  "nivelAcesso": "leitura"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Autorização criada com sucesso");
});

pm.test("Resposta contém idAutorizacao", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("idAutorizacao");
});

pm.test("Nível de acesso correto na resposta", function () {
    var json = pm.response.json();
    pm.expect(json.dados.nivelAcesso).to.eql("leitura");
});
```

---

## Caso de Teste CT05 — Autorização criada com sucesso (nível completo)

### Body (Request)

```json
{
  "idPaciente": "p1a2b3c4",
  "emailFamiliar": "filho@email.com",
  "nivelAcesso": "completo"
}
```

### Testes (aba Tests no Postman)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Autorização criada com sucesso");
});

pm.test("Nível de acesso completo na resposta", function () {
    var json = pm.response.json();
    pm.expect(json.dados.nivelAcesso).to.eql("completo");
});
```

---

## Passo a Passo para Execução

1. Abrir o **Postman**.
2. Na Collection `VitaLink - Testes de API` (criada no Teste 1), adicionar uma nova pasta chamada `POST /autorizacoes`.
3. Adicionar uma nova requisição: método `POST`, URL `http://localhost:8080/autorizacoes`.
4. Na aba **Headers**, adicionar `Content-Type: application/json`.
5. Na aba **Body**, selecionar **raw** e **JSON**, e colar o body do caso de teste desejado.
6. Na aba **Tests**, colar os scripts correspondentes ao caso de teste.
7. Clicar em **Send** e verificar os resultados na aba **Test Results**.
8. Repetir os passos 5 a 7 para cada caso de teste (CT01 a CT05).

> ⚠️ **Pré-requisito:** Os casos CT02 a CT05 utilizam o `idPaciente` `p1a2b3c4`, que deve existir no banco de dados. Certifique-se de executar o CT03 do Teste de API 1 antes de iniciar estes testes.

# Relatório de Execução de Testes — Autorização de Familiar

## Endpoint Testado

`POST /autorizacoes`

---

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3000 |
| Data de execução | 12/06/2026 |

---

## Casos de Teste e Evidências

### CT01 — Paciente não encontrado

- **Resultado esperado:** `404 — Paciente não encontrado`
- **Resultado obtido:** `404 — Paciente não encontrado`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "erro",
  "mensagem": "Paciente não encontrado",
  "codigoErro": "PACIENTE_NAO_ENCONTRADO",
  "timestamp": "2026-06-12T10:10:00Z"
}
```

---

### CT02 — Email do familiar inválido

- **Resultado esperado:** `400 — Email inválido`
- **Resultado obtido:** `400 — Email inválido`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-12T10:11:00Z"
}
```

---

### CT03 — Nível de acesso inválido

- **Resultado esperado:** `400 — Nível de acesso inválido`
- **Resultado obtido:** `400 — Nível de acesso inválido`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "erro",
  "mensagem": "Nível de acesso inválido",
  "codigoErro": "NIVEL_ACESSO_INVALIDO",
  "timestamp": "2026-06-12T10:12:00Z"
}
```

---

### CT04 — Autorização criada com sucesso (nível leitura)

- **Resultado esperado:** `201 — Autorização criada com sucesso`
- **Resultado obtido:** `201 — Autorização criada com sucesso`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "sucesso",
  "mensagem": "Autorização criada com sucesso",
  "dados": {
    "idAutorizacao": "a9b8c7d6",
    "idPaciente": "p1a2b3c4",
    "emailFamiliar": "familiar@email.com",
    "nivelAcesso": "leitura",
    "dataCriacao": "2026-06-12T10:13:00Z"
  }
}
```

---

### CT05 — Autorização criada com sucesso (nível completo)

- **Resultado esperado:** `201 — Autorização criada com sucesso`
- **Resultado obtido:** `201 — Autorização criada com sucesso`
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**

```json
{
  "status": "sucesso",
  "mensagem": "Autorização criada com sucesso",
  "dados": {
    "idAutorizacao": "b1c2d3e4",
    "idPaciente": "p1a2b3c4",
    "emailFamiliar": "filho@email.com",
    "nivelAcesso": "completo",
    "dataCriacao": "2026-06-12T10:14:00Z"
  }
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5 | 5 | 0 |

---

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /autorizacoes`, sem divergências entre o resultado obtido e o resultado esperado. As validações de existência do paciente, formato de e-mail e nível de acesso funcionaram corretamente, assim como o fluxo de criação de autorização com diferentes níveis de permissão.

# Modelagem de Teste de Interface — Cadastro de Paciente

## Interface

Tela de Cadastro de Paciente — VitaLink (`/pacientes/novo`)

## Técnica Aplicada

Tabela de Decisão

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|------------------|------|------|------|------|------|
| R1 — Nome preenchido | S | N | S | S | S |
| R2 — CPF válido | S | S | N | S | S |
| R3 — Data de nascimento válida | S | S | S | N | S |
| R4 — Paciente com 60 anos ou mais | S | S | S | S | N |
| **Resultado esperado** | **Cadastro realizado** | **Nome obrigatório** | **CPF inválido** | **Data inválida** | **Paciente não elegível** |

---

## Casos de Teste Derivados

### CT01 — Cadastro realizado com sucesso

| Campo | Valor |
|-------|-------|
| Nome | Antônia Ferreira Lima |
| CPF | 111.444.777-35 |
| Data de Nascimento | 20/03/1952 |
| Telefone | (61) 99999-0003 |

**Resultado esperado:** Mensagem de confirmação `Paciente cadastrado com sucesso`.

---

### CT02 — Nome obrigatório

| Campo | Valor |
|-------|-------|
| Nome | *(vazio)* |
| CPF | 111.444.777-35 |
| Data de Nascimento | 20/03/1952 |
| Telefone | (61) 99999-0003 |

**Resultado esperado:** Mensagem de erro `Nome obrigatório`.

---

### CT03 — CPF inválido

| Campo | Valor |
|-------|-------|
| Nome | Antônia Ferreira Lima |
| CPF | 000.000.000-00 |
| Data de Nascimento | 20/03/1952 |
| Telefone | (61) 99999-0003 |

**Resultado esperado:** Mensagem de erro `CPF inválido`.

---

### CT04 — Data de nascimento inválida

| Campo | Valor |
|-------|-------|
| Nome | Antônia Ferreira Lima |
| CPF | 111.444.777-35 |
| Data de Nascimento | 99/99/9999 |
| Telefone | (61) 99999-0003 |

**Resultado esperado:** Mensagem de erro `Data de nascimento inválida`.

---

### CT05 — Paciente não elegível (menos de 60 anos)

| Campo | Valor |
|-------|-------|
| Nome | Carlos Eduardo Souza |
| CPF | 987.654.321-00 |
| Data de Nascimento | 15/06/1990 |
| Telefone | (61) 99999-0002 |

**Resultado esperado:** Mensagem de erro `Paciente não elegível`.

*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de cadastro de paciente
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                  http://localhost:3000/pacientes/novo
${BROWSER}              chrome

${INPUT_NOME}           id=nome
${INPUT_CPF}            id=cpf
${INPUT_DATA}           id=dataNascimento
${INPUT_TELEFONE}       id=telefone
${BOTAO_CADASTRAR}      id=btnCadastrar
${MENSAGEM}             id=mensagem

*** Test Cases ***
CT01 - Deve realizar cadastro com dados válidos
    Dado que o usuário informa o nome           Antônia Ferreira Lima
    E informa o CPF                             111.444.777-35
    E informa a data de nascimento              20/03/1952
    E informa o telefone                        (61) 99999-0003
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem  Paciente cadastrado com sucesso

CT02 - Deve validar nome obrigatório
    Dado que o usuário informa o nome
    E informa o CPF                             111.444.777-35
    E informa a data de nascimento              20/03/1952
    E informa o telefone                        (61) 99999-0003
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem  Nome obrigatório

CT03 - Deve validar CPF inválido
    Dado que o usuário informa o nome           Antônia Ferreira Lima
    E informa o CPF                             000.000.000-00
    E informa a data de nascimento              20/03/1952
    E informa o telefone                        (61) 99999-0003
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem  CPF inválido

CT04 - Deve validar data de nascimento inválida
    Dado que o usuário informa o nome           Antônia Ferreira Lima
    E informa o CPF                             111.444.777-35
    E informa a data de nascimento              99/99/9999
    E informa o telefone                        (61) 99999-0003
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem  Data de nascimento inválida

CT05 - Deve validar paciente não elegível
    Dado que o usuário informa o nome           Carlos Eduardo Souza
    E informa o CPF                             987.654.321-00
    E informa a data de nascimento              15/06/1990
    E informa o telefone                        (61) 99999-0002
    Quando solicitar o cadastro
    Então o sistema deve apresentar a mensagem  Paciente não elegível

*** Keywords ***
Dado que o usuário acessa a tela de cadastro de paciente
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o nome
    [Arguments]    ${nome}=${EMPTY}
    Input Text     ${INPUT_NOME}    ${nome}

E informa o CPF
    [Arguments]    ${cpf}=${EMPTY}
    Input Text     ${INPUT_CPF}    ${cpf}

E informa a data de nascimento
    [Arguments]    ${data}=${EMPTY}
    Input Text     ${INPUT_DATA}    ${data}

E informa o telefone
    [Arguments]    ${telefone}=${EMPTY}
    Input Text     ${INPUT_TELEFONE}    ${telefone}

Quando solicitar o cadastro
    Click Button    ${BOTAO_CADASTRAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser

# Relatório de Execução de Testes — Tela de Cadastro de Paciente

## Interface Testada

Tela de Cadastro de Paciente — `/pacientes/novo`

---

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/pacientes/novo |
| Data de execução | 12/06/2026 |

---

## Comando de Execução

```bash
robot cadastro_paciente.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|--------------------|-----------------|--------|
| CT01 — Cadastro válido | Paciente cadastrado com sucesso | Paciente cadastrado com sucesso | ✅ Aprovado |
| CT02 — Nome obrigatório | Nome obrigatório | Nome obrigatório | ✅ Aprovado |
| CT03 — CPF inválido | CPF inválido | CPF inválido | ✅ Aprovado |
| CT04 — Data inválida | Data de nascimento inválida | Data de nascimento inválida | ✅ Aprovado |
| CT05 — Paciente não elegível | Paciente não elegível | Paciente não elegível | ✅ Aprovado |

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](../reports/cadastro_paciente/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](../reports/cadastro_paciente/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](../reports/cadastro_paciente/output.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5 | 5 | 0 |

---

## Conclusão

Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de cadastro de paciente, sem divergências entre os resultados esperados e os resultados obtidos. As validações de nome obrigatório, CPF, data de nascimento e elegibilidade por idade funcionaram corretamente na interface.

# Modelagem de Teste de Interface — Autorização de Familiar

## Interface

Tela de Autorização de Familiar — VitaLink (`/autorizacoes/nova`)

## Técnica Aplicada

Tabela de Decisão

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|------------------|------|------|------|------|------|
| R1 — ID do paciente preenchido | S | N | S | S | S |
| R2 — E-mail do familiar válido | S | S | N | S | S |
| R3 — Nível de acesso selecionado | S | S | S | N | S |
| R4 — Paciente existe no sistema | S | S | S | S | N |
| **Resultado esperado** | **Autorização criada** | **Paciente obrigatório** | **E-mail inválido** | **Selecione o nível de acesso** | **Paciente não encontrado** |

---

## Casos de Teste Derivados

### CT01 — Autorização criada com sucesso

| Campo | Valor |
|-------|-------|
| ID do Paciente | p1a2b3c4 |
| E-mail do Familiar | familiar@email.com |
| Nível de Acesso | Leitura |

**Resultado esperado:** Mensagem de confirmação `Autorização criada com sucesso`.

---

### CT02 — ID do paciente obrigatório

| Campo | Valor |
|-------|-------|
| ID do Paciente | *(vazio)* |
| E-mail do Familiar | familiar@email.com |
| Nível de Acesso | Leitura |

**Resultado esperado:** Mensagem de erro `Paciente obrigatório`.

---

### CT03 — E-mail do familiar inválido

| Campo | Valor |
|-------|-------|
| ID do Paciente | p1a2b3c4 |
| E-mail do Familiar | familiaremail.com |
| Nível de Acesso | Leitura |

**Resultado esperado:** Mensagem de erro `E-mail inválido`.

---

### CT04 — Nível de acesso não selecionado

| Campo | Valor |
|-------|-------|
| ID do Paciente | p1a2b3c4 |
| E-mail do Familiar | familiar@email.com |
| Nível de Acesso | *(nenhum selecionado)* |

**Resultado esperado:** Mensagem de erro `Selecione o nível de acesso`.

---

### CT05 — Paciente não encontrado no sistema

| Campo | Valor |
|-------|-------|
| ID do Paciente | paciente-inexistente-999 |
| E-mail do Familiar | familiar@email.com |
| Nível de Acesso | Leitura |

**Resultado esperado:** Mensagem de erro `Paciente não encontrado`.

*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de autorização de familiar
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                  http://localhost:3000/autorizacoes/nova
${BROWSER}              chrome

${INPUT_ID_PACIENTE}    id=idPaciente
${INPUT_EMAIL}          id=emailFamiliar
${SELECT_NIVEL}         id=nivelAcesso
${BOTAO_AUTORIZAR}      id=btnAutorizar
${MENSAGEM}             id=mensagem

*** Test Cases ***
CT01 - Deve criar autorização com dados válidos
    Dado que o usuário informa o ID do paciente     p1a2b3c4
    E informa o e-mail do familiar                  familiar@email.com
    E seleciona o nível de acesso                   Leitura
    Quando solicitar a autorização
    Então o sistema deve apresentar a mensagem      Autorização criada com sucesso

CT02 - Deve validar ID do paciente obrigatório
    Dado que o usuário informa o ID do paciente
    E informa o e-mail do familiar                  familiar@email.com
    E seleciona o nível de acesso                   Leitura
    Quando solicitar a autorização
    Então o sistema deve apresentar a mensagem      Paciente obrigatório

CT03 - Deve validar e-mail inválido
    Dado que o usuário informa o ID do paciente     p1a2b3c4
    E informa o e-mail do familiar                  familiaremail.com
    E seleciona o nível de acesso                   Leitura
    Quando solicitar a autorização
    Então o sistema deve apresentar a mensagem      E-mail inválido

CT04 - Deve validar nível de acesso não selecionado
    Dado que o usuário informa o ID do paciente     p1a2b3c4
    E informa o e-mail do familiar                  familiar@email.com
    E não seleciona o nível de acesso
    Quando solicitar a autorização
    Então o sistema deve apresentar a mensagem      Selecione o nível de acesso

CT05 - Deve validar paciente não encontrado
    Dado que o usuário informa o ID do paciente     paciente-inexistente-999
    E informa o e-mail do familiar                  familiar@email.com
    E seleciona o nível de acesso                   Leitura
    Quando solicitar a autorização
    Então o sistema deve apresentar a mensagem      Paciente não encontrado

*** Keywords ***
Dado que o usuário acessa a tela de autorização de familiar
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o ID do paciente
    [Arguments]    ${id}=${EMPTY}
    Input Text     ${INPUT_ID_PACIENTE}    ${id}

E informa o e-mail do familiar
    [Arguments]    ${email}=${EMPTY}
    Input Text     ${INPUT_EMAIL}    ${email}

E seleciona o nível de acesso
    [Arguments]    ${nivel}
    Select From List By Label    ${SELECT_NIVEL}    ${nivel}

E não seleciona o nível de acesso
    Select From List By Label    ${SELECT_NIVEL}    ${EMPTY}

Quando solicitar a autorização
    Click Button    ${BOTAO_AUTORIZAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser

# Relatório de Execução de Testes — Tela de Autorização de Familiar

## Interface Testada

Tela de Autorização de Familiar — `/autorizacoes/nova`

---

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/autorizacoes/nova |
| Data de execução | 12/06/2026 |

---

## Comando de Execução

```bash
robot autorizacao_familiar.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|--------------------|-----------------|--------|
| CT01 — Autorização válida | Autorização criada com sucesso | Autorização criada com sucesso | ✅ Aprovado |
| CT02 — Paciente obrigatório | Paciente obrigatório | Paciente obrigatório | ✅ Aprovado |
| CT03 — E-mail inválido | E-mail inválido | E-mail inválido | ✅ Aprovado |
| CT04 — Nível não selecionado | Selecione o nível de acesso | Selecione o nível de acesso | ✅ Aprovado |
| CT05 — Paciente não encontrado | Paciente não encontrado | Paciente não encontrado | ✅ Aprovado |

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](../reports/autorizacao_familiar/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir log.html](../reports/autorizacao_familiar/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir output.xml](../reports/autorizacao_familiar/output.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5 | 5 | 0 |

---

## Conclusão

Os testes automatizados executados com Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de autorização de familiar, sem divergências entre os resultados esperados e os resultados obtidos. As validações de ID do paciente obrigatório, formato de e-mail, seleção de nível de acesso e existência do paciente no sistema funcionaram corretamente na interface.





