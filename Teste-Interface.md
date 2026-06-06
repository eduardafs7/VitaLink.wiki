## Teste de Interface 1 — Limite de Familiares Vinculados
### Modelagem — Particionamento de Equivalência
**Tela:** Atendente da Clínica → seção "Vincular Familiar"

A [RN2](https://github.com/eduardafs7/VitaLink/wiki/3-%E2%80%90-Regras-de-Neg%C3%B3cio) define que cada paciente pode ter no máximo 5 familiares vinculados. O teste verifica se a interface bloqueia e exibe o erro corretamente quando o limite é atingido.

#### Partições de Equivalência — Quantidade de Familiares Vinculados
| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Quantidade válida | Paciente tem menos de 5 familiares vinculados | Familiar vinculado com sucesso — mensagem de confirmação exibida |
| P2 | Quantidade inválida | Paciente já tem 5 familiares vinculados | Mensagem de erro "Limite de familiares atingido" exibida na tela |

#### Casos de Teste

**CT01 — Partição P1: Vínculo dentro do limite**

| Campo | Valor |
|-------|-------|
| Paciente | Maria Oliveira |
| Nome | Lucas Oliveira |
| CPF | 44455566677 |
| Parentesco | Filho |
| E-mail | lucas@example.com |

**Resultado esperado:** mensagem de sucesso `"Familiar vinculado ao paciente."` exibida na tela

---

**CT02 — Partição P2: Tentativa de vincular o 6º familiar**

| Campo | Valor |
|-------|-------|
| Paciente | Maria Oliveira (já com 5 familiares) |
| Nome | Familiar Excedente |
| CPF | 99988877766 |
| Parentesco | Sobrinho |
| E-mail | excedente@example.com |

**Resultado esperado:** mensagem de erro `"Limite de familiares atingido"` exibida na tela, sem criação do vínculo

---

### Implementação — Passo a Passo
**Pré-condição:** backend rodando em `http://localhost:3000` e frontend acessível em `http://localhost:5173`.

**CT01:**
1. Acessar o frontend e clicar na aba **Atendente da Clínica**
2. Na seção **Vincular Familiar**, selecionar o paciente **Maria Oliveira**
3. Preencher os campos com os dados do CT01
4. Clicar em **Vincular**

**CT02:**
1. Repetir o processo do CT01 mais 3 vezes com CPFs diferentes até Maria ter 5 familiares
2. Na seção **Vincular Familiar**, manter selecionado o paciente **Maria Oliveira**
3. Preencher os campos com os dados do CT02
4. Clicar em **Vincular**

### Resultados
Ferramenta: navegador (frontend React + Vite)
**URL:** `http://localhost:5173`

<br>


| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 | Mensagem de sucesso exibida na tela | Mensagem de sucesso exibida na tela | ✅ Aprovado |
| CT02 | Mensagem de erro "Limite de familiares atingido" | Mensagem de erro "Limite de familiares atingido" | ✅ Aprovado |

## **CT01 — Vínculo dentro do limite**

<br>

<img width="1550" height="825" alt="fvinculado" src="https://github.com/user-attachments/assets/d1d1c170-ffd6-4a70-8bb4-116caeaf3fe7" />

<br>


## **CT02 — Tentativa de vincular o 6º familiar**

<br>


<img width="1490" height="848" alt="limite" src="https://github.com/user-attachments/assets/4e36b5dd-bc06-4fb3-a4d1-e68b936124b6" />

<br>


***

<img width="1453" height="390" alt="Captura de tela 2026-06-06 003853" src="https://github.com/user-attachments/assets/bf6b968f-b4ce-4b0c-917b-e880d281990e" />