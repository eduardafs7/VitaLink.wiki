Ordenados de Alta → Média → Baixa prioridade.


🔴 **Alta Prioridade**

## RF01 — Cadastro de Paciente

**Referências:** RN03, HdU08 <br>
**Descrição:** O sistema deve permitir que a equipe da clínica cadastre pacientes idosos com nome, CPF, data de nascimento e contato.

### Cenários: 

**Cadastro bem-sucedido de paciente**

  Dado que o atendente está autenticado no painel administrativo <br> 
  Quando ele preenche nome, CPF, data de nascimento e contato do paciente <br> 
  E clica em "Salvar" <br>
  Então o paciente deve aparecer na lista de pacientes cadastrados <br>
  E uma mensagem de confirmação deve ser exibida <br>

**Cadastro com CPF já existente**

  Dado que o atendente está autenticado no painel administrativo <br>
  Quando ele tenta cadastrar um paciente com um CPF já registrado <br>
  E clica em "Salvar" <br>
  Então o sistema deve exibir a mensagem "CPF já cadastrado" <br>
  E o cadastro não deve ser concluído <br>

## RF02 — Vínculo de Familiar Autorizado

**Referências:** RN01, RN02, HdU01 <br>
**Descrição:** O sistema deve permitir que a clínica vincule até 5 familiares a um paciente, registrando nome, CPF e grau de parentesco.

### Cenários: 

**Vínculo de familiar com sucesso** <br>

  Dado que o atendente está no perfil de um paciente cadastrado <br>
  Quando ele adiciona um familiar com nome, CPF e parentesco <br>
  E clica em "Vincular" <br>
  Então o familiar deve aparecer na lista de familiares do paciente <br>
  E deve receber um e-mail com instruções de acesso <br>

**Tentativa de vincular o 6º familiar** <br>

  Dado que o paciente já possui 5 familiares vinculados <br>
  Quando o atendente tenta adicionar um novo familiar <br>
  Então o sistema deve exibir "Limite de familiares atingido" <br>
  E o vínculo não deve ser criado <br>

## RF03 — Autenticação de Usuários

**Referências:** RN01, RN08, HdU01 <br>
**Descrição:** O sistema deve autenticar familiares e equipe da clínica com e-mail e senha, com perfis de acesso distintos.

### Cenários:

**Login bem-sucedido de familiar**

Dado que o familiar possui cadastro ativo no sistema <br>
Quando ele informa e-mail e senha corretos na tela de login <br>
Então deve ser redirecionado para o painel do familiar <br>
E deve visualizar apenas os dados do(s) paciente(s) aos quais está vinculado <br>

**Login com credenciais inválidas**

Dado que o usuário está na tela de login <br>
Quando ele informa e-mail ou senha incorretos <br>
Então o sistema deve exibir "E-mail ou senha inválidos" <br>
E não deve conceder acesso <br>

## RF04 — Visualização de Consultas Agendadas

**Referências:** RN01, HdU02 <br>
**Descrição:** O sistema deve exibir ao familiar a lista de consultas agendadas do paciente, com data, hora, especialidade e médico responsável.

### Cenários:

**Familiar visualiza consultas do paciente** 

Dado que o familiar está autenticado <br>
E o paciente vinculado possui consultas agendadas <br>
Quando ele acessa a aba "Consultas" <br>
Então deve ver a lista com data, hora, especialidade e médico de cada consulta <br>

**Paciente sem consultas agendadas**

Dado que o familiar está autenticado <br>
E o paciente vinculado não possui consultas agendadas <br>
Quando ele acessa a aba "Consultas" <br>
Então o sistema deve exibir a mensagem "Nenhuma consulta agendada no momento" <br>

## RF05 — Agendamento de Consulta pelo Familiar

**Referências:** RN04, HdU03 <br>
**Descrição:** O sistema deve permitir que o familiar solicite agendamento de consulta, com escolha de especialidade e horários disponíveis, sujeito à confirmação da clínica.

### Cenários:

**Solicitação de agendamento bem-sucedida**

Dado que o familiar está autenticado <br>
Quando ele seleciona especialidade, data e horário disponíveis <br>
E clica em "Solicitar Agendamento" <br>
Então a solicitação deve ser registrada com status "Aguardando confirmação" <br>
E a clínica deve receber uma notificação da solicitação <br>

**Agendamento confirmado pela clínica**

Dado que existe uma solicitação de agendamento pendente <br>
Quando o atendente confirma a solicitação no painel administrativo <br>
Então o status deve mudar para "Confirmado" <br>
E o familiar deve receber uma notificação de confirmação <br>


**🟡 Média Prioridade**

## RF06 — Cancelamento de Consulta

**Referências:** RN06, RN07, HdU04 <br>
**Descrição:** O sistema deve permitir cancelamento de consulta pelo familiar com até 24h de antecedência, registrando o evento no histórico.

### Cenários:

**Cancelamento dentro do prazo permitido**

Dado que o familiar está autenticado <br>
E a consulta ocorrerá em mais de 24 horas <br>
Quando ele clica em "Cancelar consulta" e confirma a ação <br>
Então a consulta deve ter status alterado para "Cancelada" <br>
E o cancelamento deve ser registrado com data, hora e usuário responsável <br>

**Tentativa de cancelamento fora do prazo**

Dado que a consulta ocorrerá em menos de 24 horas <br>
Quando o familiar tenta cancelar <br>
Então o sistema deve exibir "Prazo para cancelamento encerrado. Entre em contato com a clínica." <br>
E não deve permitir o cancelamento <br>

## RF07 — Liberação e Visualização de Resultados de Exames

**Referências:** RN05, HdU05, HdU06 <br>
**Descrição:** O sistema deve permitir que a clínica libere resultados de exames e que familiares os visualizem somente após essa liberação.

### Cenários:

**Atendente libera resultado de exame**

Dado que um resultado de exame foi anexado ao perfil do paciente <br>
Quando o atendente clica em "Liberar para familiares" <br>
Então o resultado deve ficar visível no painel dos familiares vinculados <br>
E uma notificação deve ser enviada a eles <br>

**Familiar tenta acessar exame não liberado**

Dado que um exame foi anexado mas ainda não liberado <br>
Quando o familiar acessa a aba "Exames" <br>
Então o exame deve aparecer como "Aguardando liberação" <br>
E o conteúdo não deve estar acessível <br>

## RF08 — Notificações Automáticas
**Referências:** RN07, HdU07 <br>
**Descrição:** O sistema deve enviar notificações (e-mail ou in-app) para familiares em eventos como: consulta confirmada, consulta cancelada, exame liberado e lembrete 24h antes de consulta.

### Cenários:

**Notificação de lembrete de consulta**
Dado que uma consulta está confirmada para o dia seguinte <br>
Quando faltarem exatamente 24 horas para o horário da consulta <br>
Então o sistema deve enviar uma notificação ao(s) familiar(es) vinculado(s) <br>
Com a data, hora, especialidade e nome do médico <br>

**Notificação de exame liberado**

Dado que o atendente liberou um resultado de exame <br>
Quando a liberação for confirmada pelo sistema <br>
Então todos os familiares vinculados ao paciente devem receber uma notificação <br>
Informando que o resultado já está disponível para visualização <br>


**🟢 Baixa Prioridade**

## RF09 — Histórico de Ações dos Familiares

**Referências:** RN07, HdU08 <br>
**Descrição:** O sistema deve manter um log de todas as ações realizadas por familiares, exibível no painel administrativo.

### Cenários:

**Administrador consulta histórico de ações**

Dado que o administrador está autenticado no painel <br>
Quando ele acessa o histórico de um paciente <br>
Então deve ver uma lista de ações com data, hora, tipo de ação e familiar responsável <br>

**Histórico sem registros**

Dado que o administrador está autenticado no painel <br>
E nenhuma ação foi realizada por familiares para aquele paciente <br>
Quando ele acessa o histórico <br>
Então o sistema deve exibir "Nenhuma ação registrada para este paciente" <br>

## RF10 — Painel Resumo para o Familiar (Dashboard)

**Referências:** HdU02, HdU05, HdU07 <br>
**Descrição:** O sistema deve exibir ao familiar, na tela inicial, um resumo com próximas consultas, exames pendentes de leitura e notificações recentes.

### Cenários:

**Familiar acessa o dashboard com dados disponíveis**

Dado que o familiar está autenticado e possui paciente vinculado <br>
Quando ele acessa a tela inicial <br>
Então deve ver a próxima consulta agendada <br>
E a quantidade de exames liberados ainda não visualizados <br>
E as últimas 3 notificações recebidas <br>

**Familiar acessa o dashboard sem dados**

Dado que o familiar está autenticado <br>
E não há consultas agendadas nem exames liberados <br>
Quando ele acessa a tela inicial <br>
Então o sistema deve exibir "Nenhuma informação disponível no momento" <br>