
## Template
 
Este documento define o padrão adotado pelo grupo para criação e documentação dos Casos de Teste (CT) de Caixa Preta do projeto VitaLink.
 
---
 
## Estrutura do Caso de Teste
 
| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| **ID do Teste** | Identificador único estruturado | CT-PE-01, CT-BVA-01, CT-TD-01 |
| **Título do Cenário** | Descrição clara e concisa do objetivo | Cadastro de paciente com dados válidos |
| **Tipo de Teste** | Teste de Aceite (fluxo feliz) ou Controle de Falha (tratamento de erros) | Teste de Aceite |
| **Técnica Aplicada** | PE, BVA ou TD | Partição de Equivalência (PE) |
| **Requisito / Regra** | RF ou RN relacionado | RF01, RN03 |
| **Pré-condições** | Estado necessário do sistema antes de executar | Backend rodando em http://localhost:3000 |
| **Dados de Entrada** | Valores exatos usados no teste | `{ "name": "João Silva", "cpf": "11122233344" }` |
| **Passo a Passo** | Sequência de etapas para executar o teste | 1. Acessar o endpoint... 2. Enviar os dados... |
| **Resultado Esperado** | Comportamento correto que o sistema deve apresentar | HTTP 201 — paciente cadastrado |
| **Status** | Estado atual | A executar / Aprovado / Reprovado |
 
---
 
## Instruções para Criação e Uso
 
**Padrão de ID:**
- `CT-PE-[XX]` — Particionamento de Equivalência

- `CT-BVA-[XX]` — Análise de Valor de Borda

- `CT-TD-[XX]` — Tabela de Decisão

**Tipos de teste:**

* **Teste de Aceite:** valida o fluxo feliz — entradas válidas produzem o resultado correto

* **Controle de Falha:** valida que entradas inválidas são rejeitadas com mensagem de erro adequada, sem retornar erro 500 nem persistir dados incorretos.

* **Independência de execução:** o passo a passo deve ser autoexplicativo — qualquer membro do grupo ou o professor deve conseguir executar o teste sem explicações adicionais.

* **Coerência com o sistema:** todos os casos devem refletir o comportamento real do código. Mensagens de erro, status HTTP e regras de negócio foram verificados diretamente no código-fonte.