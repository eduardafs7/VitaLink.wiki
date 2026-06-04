# TABELA FMEA # 

|Código|Função|Modo de Falha|Efeito da Falha|Causa da Falha|S(Severidade)|O(Ocorrência)|D(Detecção)|NPR(Número de Prioridade de Risco)|Ações Recomendadas|
|:---:|:---:|:---:|:---:| :---:| :---:| :---:| :---:| :---:| :---:|
|F01|Permitir CPF duplicado|Dados incoerentes|Falha na validação|Falha na validação|8|4|3|93|Validar unicidade|
|F02|Cadastro de paciente|Salvar paciente sem campos obrigatórios|Salvar paciente sem campos obrigatórios|Falha de validação|7|4|3|84|Testes de campos obrigatórios|
|F03|Vincular familiar|Permitir mais de 5 familiares|Violação RN02|Regra não aplicada|6|4|3|72|Teste de limite|
|F04|Vincular familiar|Familiar não vinculado corretamente|Acesso indisponível|Erro de persistência|7|3|4|84|Teste de banco|
|F05|Vincular familiar|E-mail de acesso não enviado|Familiar sem acesso|Falha notificação|5|5|5|125|Teste de envio|
|F06|Login|Usuário válido não consegue acessar|Bloqueio de uso|Erro autenticação|8|4|3|96|Testes de login|
|F07|Login|Usuário inválido consegue acessar|Vazamento de dados|Falha segurança|10|2|5|100|Teste de autenticação|
|F08|Controle de acesso|Familiar vê paciente não vinculado|Violação LGPD|Falha autorização|10|2|6|120|Teste de permissão|
|F09|Consultas|Consultas não exibidas|Perda de informação|Erro consulta banco|7|3|4|84|Teste funcional|
|F10|Consultas|Consulta exibida com dados errados|Decisão incorreta|Dados inconsistentes|8|3|4|96|Validação de dados|
|F11|Agendamento|Solicitação não registrada|Consulta perdida|Erro gravação|8|4|4|128|Teste de persistência|
|F12|Agendamento|Status não muda para confirmado|Informação incorreta|Falha workflow|7|4|4|112|Teste de fluxo|
|F13|Cancelamento|Permitir cancelar após 24h|Violação RN06|Regra incorreta|7|3|3|63|Teste de regra|
|F14|Cancelamento|Não registrar cancelamento em log|Falta de rastreabilidade|Falha auditoria|8|3|5|120|Teste de log|
|F15|Exames|Exame não liberado aparece visível|Vazamento de dados médicos|Falha autorização|10|2|6|120|Teste de acesso|
|F16|Exames|Exame liberado não aparece|Informação indisponível|Erro atualização|7|4|4|112|Teste de visualização|
|F17|Notificações|Lembrete não enviado|Falta de acompanhamento|Falha agendamento|5|5|5|125|Teste automatizado|
|F18|Notificações|Notificação enviada para familiar errado|Exposição de dados|Falha vínculo|10|2|6|120|Teste de destinatário|
|F19|Histórico de ações|Log não registra ações|Perda de auditoria|Falha persistência|8|3|5|120|Teste de auditoria|
|F20|Dashboard|Informações resumidas incorretas|Usuário mal informado|Erro agregação|6|4|4|96|Teste de dashboard|


