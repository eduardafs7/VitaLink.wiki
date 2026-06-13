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
