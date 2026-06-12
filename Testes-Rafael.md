# 🌐 Engenharia de Qualidade - Testes de API (Postman)

Este documento centraliza a modelagem, documentação de endpoints, scripts de validação e relatórios de execução dos testes realizados via API no sistema **VitaLink**[cite: 2, 3].

---

## 🔑 Teste de API 1: Cadastro de Usuário (POST /users)

### 📌 1. Modelagem — Particionamento de Equivalência (PE)
| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Dados Válidos | Usuário com email, senha e role válidos | Registrado com sucesso (HTTP 201) |
| **P2** | Email Inválido | Email em formato incorreto | Email inválido (HTTP 400) |
| **P3** | Senha Inválida | Senha com menos de 8 caracteres | Senha inválida (HTTP 400) |
| **P4** | Email Duplicado | Tentativa de cadastrar um email já existente | Email já cadastrado (HTTP 409)[cite: 2] |

### 🛠️ 2. Casos de Teste Estruturados
*   **CT01 — Partição P1: Dados Válidos**
    *   **Payload de Requisição:**
```json
        {
          "name": "Novo Usuário",
          "email": "novo.usuario@example.com",
          "passwordHash": "senhaSegura123",
          "role": "FAMILY",
          "patientIds": []
        }
        ```
    *   **Resultado Esperado:** HTTP 201 Created `{"status": "sucesso", "mensagem": "Registrado com sucesso"}`[cite: 2]

*   **CT02 — Partição P2: Email Inválido**
    *   **Payload de Requisição:**
```json
        {
          "name": "Usuário Inválido",
          "email": "usuario.invalido.com",
          "passwordHash": "senhaSegura123",
          "role": "FAMILY",
          "patientIds": []
        }
        ```
    *   **Resultado Esperado:** HTTP 400 Bad Request `{"status": "erro", "mensagem": "Email inválido", "codigoErro": "EMAIL_INVALIDO"}`[cite: 2]

*   **CT03 — Partição P3: Senha Inválida**
    *   **Payload de Requisição:**
```json
        {
          "name": "Usuário Senha Curta",
          "email": "usuario.senha.curta@example.com",
          "passwordHash": "123",
          "role": "FAMILY",
          "patientIds": []
        }
        ```
    *   **Resultado Esperado:** HTTP 400 Bad Request `{"status": "erro", "mensagem": "Senha inválida", "codigoErro": "SENHA_INVALIDA"}`[cite: 2]

*   **CT04 — Partição P4: Email Duplicado**
    *   **Payload de Requisição:**
```json
        {
          "name": "Ana Oliveira",
          "email": "ana.familia@example.com",
          "passwordHash": "familia123",
          "role": "FAMILY",
          "patientIds": ["pat_maria"]
        }
        ```
    *   **Resultado Esperado:** HTTP 409 Conflict `{"status": "erro", "mensagem": "Email já cadastrado", "codigoErro": "EMAIL_DUPLICADO"}`[cite: 2]

### 📝 3. Documentação Ténica do Endpoint
*   **Método / Rota:** `POST /users`[cite: 2]
*   **Descrição:** Responsável pelo cadastro de novos usuários (familiares, atendentes ou administradores), validando formato do email, tamanho mínimo de senha e unicidade na base[cite: 2].
*   **Headers:** `Content-Type: application/json`[cite: 2]

### 🚀 4. Implementação de Automação (Postman - Tests)
*   **URL Base:** `POST http://localhost:3000/api/users`[cite: 2]

```javascript
// CT01 — Validação de Sucesso
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Registrado com sucesso");
});

// CT02 — Validação de Email Inválido
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de erro de email", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email inválido");
});

// Script para CT01 (Sucesso)
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Status da consulta deve ser Cancelada", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("Cancelada");
});

---

### 🖥️ Opção 2: Criar uma página única chamada `"13 - Testes de Interface"`
*Clique em "New Page", mude o título para `13 - Testes de Interface` e cole o código abaixo:*

```markdown
# 🖥️ Engenharia de Qualidade - Testes de Interface (Robot Framework)

Este documento agrupa a modelagem por tabelas de decisão, scripts de automação baseados em Selenium e o resultado da execução visual das interfaces do **VitaLink**[cite: 4, 5].

---

## 👤 Teste de UI 1: Cadastro de Paciente (AdminPortal)

### 📌 1. Modelagem por Tabela de Decisão
| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
| :--- | :---: | :---: | :---: | :---: |
| **R1 — Nome preenchido** | S | N | S | S |
| **R2 — CPF válido e único** | S | S | N | S |
| **R3 — Data de Nascimento válida** | S | S | S | N |
| **Resultado Esperado** | **Cadastro OK** | **Nome Obrigatório** | **CPF Duplicado** | **Data Inválida** |

### 🤖 2. Script de Automação (Robot Framework)
```robotframework
*** Settings ***
Library    SeleniumLibrary
Suite Setup       Dado que o usuário acessa a tela de administração
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:3000
${BROWSER}             chrome
${INPUT_NOME}          id=patient-name
${INPUT_CPF}           id=patient-cpf
${INPUT_DATANASC}      id=patient-birthDate
${BOTAO_CADASTRAR}     xpath=//button[contains(., 'Cadastrar paciente')]
${MENSAGEM}            xpath=//span[contains(@class, 'status')]

*** Test Cases ***
CT01 - Deve realizar cadastro de paciente com dados válidos
    Dado que o usuário informa o nome do paciente    Paciente Teste
    E informa o CPF do paciente    11122233344
    E informa a data de nascimento do paciente    1990-01-01
    Quando solicitar o cadastro do paciente
    Então o sistema deve apresentar a mensagem de sucesso    Paciente cadastrado.