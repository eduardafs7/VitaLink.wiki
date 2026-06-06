# CONTROLE DE RISCO

## **Controle de Risco  1**

**Validação de CPF Duplicado**

**Modo de Falha Controlado:** FM01 – Permitir cadastro de paciente com CPF já existente.

**Descrição sucinta do teste:**

Cadastrar um paciente com CPF válido e, em seguida, tentar cadastrar outro paciente utilizando o mesmo CPF. O sistema deve impedir o cadastro e exibir a mensagem de CPF já cadastrado.

## **Controle de Risco  2**

**Validação de Campos Obrigatórios**

**Modo de Falha Controlado:** FM02 – Permitir cadastro de paciente sem preenchimento dos campos obrigatórios.

**Descrição sucinta do teste:**

Tentar cadastrar um paciente deixando campos obrigatórios em branco. O sistema deve impedir a gravação e informar os campos pendentes.

## **Controle de Risco  3**

**Limite de Familiares Vinculados**

**Modo de Falha Controlado:** FM03 – Permitir mais de cinco familiares vinculados ao mesmo paciente.

**Descrição sucinta do teste:**

Cadastrar cinco familiares para um paciente e tentar adicionar um sexto. O sistema deve bloquear a operação e exibir mensagem de limite atingido.

## **Controle de Risco  4**

**Vínculo de Familiar**

**Modo de Falha Controlado:** FM04 – Familiar não vinculado corretamente ao paciente.

**Descrição sucinta do teste:**

Cadastrar um familiar e verificar se ele aparece na lista de familiares vinculados ao paciente e se possui acesso apenas ao paciente correspondente.

## **Controle de Risco  5**

**Envio de E-mail de Acesso**

**Modo de Falha Controlado:** FM05 – E-mail de acesso não enviado ao familiar.

**Descrição sucinta do teste:**

Após o vínculo do familiar, verificar o recebimento do e-mail contendo as instruções de acesso ao sistema.

## **Controle de Risco  6**

**Login com Credenciais Válidas**

**Modo de Falha Controlado:** FM06 – Usuário válido não consegue acessar o sistema.

**Descrição sucinta do teste:**

Realizar login utilizando credenciais válidas e verificar o redirecionamento correto para o painel do usuário.

## **Controle de Risco  7**

**Login com Credenciais Inválidas**

**Modo de Falha Controlado:** FM07 – Usuário inválido consegue acessar o sistema.

**Descrição sucinta do teste:**

Tentar autenticação com credenciais incorretas e verificar se o acesso é negado.

## **Controle de Risco  8**

**Controle de Permissões**

**Modo de Falha Controlado:** FM08 – Familiar visualiza dados de paciente não vinculado.

**Descrição sucinta do teste:**

Autenticar um familiar e tentar acessar informações de outro paciente sem vínculo. O sistema deve bloquear o acesso.

## **Controle de Risco 9**

**Consulta de Agendamentos**

**Modo de Falha Controlado: **FM09 – Consultas agendadas não são exibidas.

**Descrição sucinta do teste:**

Acessar a área de consultas de um paciente que possua consultas cadastradas e verificar a exibição correta dos dados.

## **Controle de Risco  10**

**Integridade dos Dados das Consultas**

**Modo de Falha Controlado:** FM10 – Consulta exibida com informações incorretas.

**Descrição sucinta do teste:**

Comparar os dados exibidos na tela com os dados armazenados no banco de dados.

## **Controle de Risco  11**

**Solicitação de Agendamento**

**Modo de Falha Controlado:** FM11 – Solicitação de agendamento não registrada.

**Descrição sucinta do teste:**

Solicitar um agendamento e verificar a criação do registro com status "Aguardando confirmação".

## **Controle de Risco  12**

**Confirmação de Agendamento**

**Modo de Falha Controlado:** FM12 – Status do agendamento não atualizado para confirmado.

**Descrição sucinta do teste:**

Confirmar uma solicitação pelo painel administrativo e verificar a atualização do status.

## **Controle de Risco 13**

**Cancelamento Dentro do Prazo**

**Modo de Falha Controlado:** FM13 – Permitir cancelamento fora das regras definidas.

**Descrição sucinta do teste:**

Tentar cancelar consultas dentro e fora do prazo de 24 horas e verificar o comportamento esperado.

## **Controle de Risco  14**

**Registro de Cancelamentos**

**Modo de Falha Controlado:** FM14 – Cancelamento não registrado em histórico.

**Descrição sucinta do teste:**

Cancelar uma consulta e verificar a existência do registro correspondente no log do sistema.

## **Controle de Risco  15**

**Controle de Liberação de Exames**

**Modo de Falha Controlado:** FM15 – Exame não liberado disponível para visualização.

**Descrição sucinta do teste:**

Anexar um exame sem liberá-lo e verificar se o conteúdo permanece inacessível ao familiar.

## **Controle de Risco  16**

**Disponibilização de Exames Liberados**

**Modo de Falha Controlado:** FM16 – Exame liberado não aparece para o familiar.

**Descrição sucinta do teste:**

Liberar um exame e verificar sua disponibilidade na área de exames do familiar.

## **Controle de Risco  17**

**Envio de Lembretes Automáticos**

**Modo de Falha Controlado:** FM17 – Lembrete de consulta não enviado.

**Descrição sucinta do teste:**

Simular uma consulta marcada para as próximas 24 horas e verificar o envio da notificação.

## **Controle de Risco  18**

**Destinatário das Notificações**

**Modo de Falha Controlado:** FM18 – Notificação enviada para familiar incorreto.

**Descrição sucinta do teste:**

Verificar se apenas os familiares vinculados recebem notificações relacionadas ao paciente.

## **Controle de Risco  19**

**Registro de Histórico de Ações**

**Modo de Falha Controlado:** FM19 – Histórico de ações não registrado.

**Descrição sucinta do teste:**

Executar ações de agendamento e cancelamento e validar a criação dos registros de auditoria.

## **Controle de Risco  20**

**Dashboard do Familiar**

**Modo de Falha Controlado:** FM20 – Dashboard exibe informações incorretas.

**Descrição sucinta do teste:**
Comparar as informações exibidas no painel inicial com os dados reais cadastrados no sistema.


