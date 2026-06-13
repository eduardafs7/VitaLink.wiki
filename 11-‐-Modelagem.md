# 11 — Modelagem de Testes (Caixa Preta)
 
Esta página reúne os casos de teste de caixa preta do projeto VitaLink, organizados por técnica. Cada link leva à página individual do caso de teste.
 
Os casos cobrem os dois tipos exigidos:
-  **Testes de Aceite** — fluxo feliz, entradas válidas
-  **Testes de Controle de Falha** — entradas inválidas, validações e bloqueios
---

## Particionamento de Equivalência (PE)
 
| ID | Título | Tipo | Requisito |
|----|--------|------|-----------|
| [CT-PE-01](./CT-PE-01) | Cadastro de paciente com dados válidos | Aceite | RF01 |
| [CT-PE-02](./CT-PE-02) | Cadastro de paciente com CPF duplicado | Controle de Falha | RF01, RN03 |
| [CT-PE-03](./CT-PE-03) | Vínculo de familiar dentro do limite | Aceite | RF02, RN02 |
| [CT-PE-04](./CT-PE-04) | Vínculo de familiar acima do limite (6º familiar) | Controle de Falha | RF02, RN02 |
 
## Análise de Valor de Borda (BVA)
 
| ID | Título | Tipo | Requisito |
|----|--------|------|-----------|
| [CT-BVA-01](./CT-BVA-01) | Cancelamento com mais de 24h de antecedência | Aceite | RF06, RN06 |
| [CT-BVA-02](./CT-BVA-02) | Cancelamento com menos de 24h de antecedência | Controle de Falha | RF06, RN06 |
 
## Tabela de Decisão (TD)
 
| ID | Título | Tipo | Requisito |
|----|--------|------|-----------|
| [CT-TD-01](./CT-TD-01) | Cadastro de paciente — combinações de campos obrigatórios | Aceite + Controle de Falha | RF01 |
| [CT-TD-02](./CT-TD-02) | Vínculo de familiar — combinações de campos obrigatórios | Aceite + Controle de Falha | RF02 |

---
