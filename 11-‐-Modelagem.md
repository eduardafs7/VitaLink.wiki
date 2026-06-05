# 🗺️ Engenharia de Qualidade - Modelagem de Testes (Caixa Preta)

Esta página reúne a modelagem de casos de teste aplicados sobre as regras de negócio de pacientes (`Patient`) e agendamentos (`Appointment`) do sistema **VitaLink**.

---

## 🟢 1. Testes de Aceite (Fluxo Feliz e Regras de Negócio)

### CT-PE-01: Cadastro de Paciente Adulto
* **Técnica:** Particionamento de Equivalência (PE)
* **Pré-condições:** Usuário autenticado na tela de gerenciamento de pacientes.

| Campo | Dados de Entrada | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- |
| **Nome** | Diego Silva | Sistema armazena os dados, retorna HTTP `201 Created` e confirma o cadastro. | A executar |
| **Idade** | 30 anos (Classe Válida: 18 a 59) | | |

* **Passo a Passo:** 
1. Acessar o formulário de cadastro de pacientes.
2. Inserir os dados de entrada acima.
3. Clicar em "Salvar".

---

### CT-BVA-01: Idade Mínima de Idoso na Fronteira
* **Técnica:** Análise de Valor de Borda (BVA)
* **Pré-condições:** Estar na tela de cadastro de novos pacientes.

| Campo | Dados de Entrada | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- |
| **Idade** | 60 anos (Fronteira exata limite inferior) | O sistema aceita o cadastro e atribui internamente a tag de atendimento prioritário/idoso. | A executar |

* **Passo a Passo:** 
1. Iniciar o formulário de cadastro de paciente.
2. No campo correspondente à idade do paciente, informar o valor `60`.
3. Enviar os dados para o backend.

---

### CT-TD-01: Agendamento Prioritário de Exame Confirmado
* **Técnica:** Tabela de Decisão (TD)
* **Pré-condições:** O paciente e o médico correspondente devem existir na base de dados (`memory-store.js`).

| Condição/Variável | Dados de Entrada | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- |
| **Urgente?** | true | O agendamento é registrado com sucesso com prioridade máxima no sistema. | A executar |
| **Exame Anexo?** | true | | |

* **Passo a Passo:** 
1. Acessar o módulo de agendamentos (`appointment-routes`).
2. Marcar a flag de "Atendimento Prioritário/Urgente".
3. Fazer o upload do pedido médico do exame.
4. Confirmar o agendamento.

---

## 🔴 2. Testes de Controle de Falha (Validações e Erros)

### CT-PE-03: Bloqueio de Idade Negativa
* **Técnica:** Particionamento de Equivalência (PE)
* **Pré-condições:** Formulário de cadastro de paciente aberto.

| Campo | Dados de Entrada | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- |
| **Idade** | -5 anos (Classe Inválida) | O sistema intercepta a requisição, impede o envio e exibe o alerta: *"Por favor, insira uma idade válida."* | A executar |

* **Passo a Passo:** 
1. No campo de preenchimento de idade, inserir o valor `-5`.
2. Tentar submeter o formulário clicando em "Salvar".

---

### CT-BVA-02: Limite Mínimo de Idade Inválida
* **Técnica:** Análise de Valor de Borda (BVA)
* **Pré-condições:** O formulário de registro de paciente deve estar visível.

| Campo | Dados de Entrada | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- |
| **Idade** | -1 ano (Valor imediatamente abaixo do limite inferior válido) | O backend rejeita a operação com status HTTP `400 Bad Request` através do tratamento presente em `src/entities/errors.js`. | A executar |

* **Passo a Passo:** 
1. Digitar o valor `-1` no campo destinado à idade.
2. Clicar na ação de confirmação de envio.

---

### CT-TD-02: Bloqueio de Agendamento por Falta de Dados
* **Técnica:** Tabela de Decisão (TD)
* **Pré-condições:** Tela de agendamento aberta.

| Condição/Variável | Dados de Entrada | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- |
| **Médico Selecionado?**| false | O sistema impede a gravação e dispara uma mensagem exigindo a seleção obrigatória do profissional. | A executar |
| **Data Escolhida?** | true | | |

* **Passo a Passo:** 
1. Ir para a tela de marcação de consulta.
2. Preencher a data, mas deixar o campo do médico em branco.
3. Tentar finalizar o agendamento.