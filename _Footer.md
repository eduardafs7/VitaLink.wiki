# 📋 Modelo de Caso de Teste (Template)

Este documento apresenta o padrão oficial adotado para a criação, estruturação e documentação dos Casos de Teste (CT) de Caixa Preta do projeto VitaLink.

## 📄 Estrutura do Caso de Teste

| Campo | Descrição | Exemplo |
| :--- | :--- | :--- |
| **ID do Teste** | Identificador único estruturado do caso de teste. | CT-PE-01, CT-BVA-02, CT-TD-01 |
| **Título do Cenário** | Descrição clara e concisa do objetivo do teste. | Validar limite de caracteres do nome. |
| **Tipo de Teste** | **Teste de Aceite** (Fluxo feliz) ou **Controle de Falha** (Tratamento de erros). | Teste de Aceite |
| **Técnica Aplicada** | Técnica utilizada: PE (Partição), BVA (Limites) ou TD (Tabela de Decisão). | Análise de Valor Limite (BVA) |
| **Pré-condições** | O que o sistema ou o estado dos dados necessita para rodar o teste. | Paciente deve estar cadastrado no sistema. |
| **Dados de Entrada** | Os valores exatos informados nos campos de entrada do sistema. | Idade = 0 |
| **Passo a Passo** | Sequência lógica de etapas para executar a validação. | 1. Ir para a rota... / 2. Inserir dado... |
| **Resultado Esperado**| O comportamento correto que o sistema deve apresentar. | Exibição de alerta informando erro no campo. |
| **Status** | Estado atual do teste (Padrão inicial: `A executar`). | A executar |

---

## 🛠️ Instruções para Criação e Uso
1. **Padrão de ID:** 
   * `CT-PE-[XX]` para Particionamento de Equivalência
   * `CT-BVA-[XX]` para Análise de Valor Limite (Borda)
   * `CT-TD-[XX]` para Tabela de Decisão
2. **Independência de Execução:** O passo a passo deve ser autoexplicativo, permitindo que qualquer membro do grupo ou o professor consiga executar o teste perfeitamente.
3. **Casos de Controle de Falha:** Devem sempre focar em entradas inválidas, verificando se o sistema se comporta de forma segura (mensagens de erro amigáveis, bloqueios de requisição) em vez de quebrar (retornar Erro 500).

# Caso de Teste: CT-PE-01

* **Título do Cenário:** Validar o cadastro bem-sucedido de um paciente na faixa etária adulta.
* **Tipo de Teste:** Teste de Aceite
* **Técnica Aplicada:** Particionamento de Equivalência (PE)
* **Pré-condições:** O sistema deve estar ativo e o usuário autenticado na tela de gerenciamento de pacientes (`patient-routes`).

### Dados de Entrada
* **Nome:** Diego Silva
* **Idade:** 30 anos (Classe Válida: Idade entre 18 e 59 anos)

### Passo a Passo
1. Navegar até a seção de cadastro de pacientes no VitaLink.
2. Preencher o campo "Nome" com `Diego Silva`.
3. Preencher o campo "Idade" com `30`.
4. Clicar em "Salvar".

### Resultado Esperado
O sistema armazena os dados com sucesso, retorna status HTTP `201 Created` e exibe a mensagem de confirmação do cadastro.