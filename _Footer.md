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

# MATRIZ FMEA(Tabela com Legendas) 

<table>
  <tr>
    <th colspan="2">OCORRÊNCIA</th>
    <th colspan="2">SEVERIDADE</th>
  </tr>
  <tr>
    <th>Classificação</th>
    <th>Probabilidade</th>
    <th>Classificação</th>
    <th>Critério</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Remota/Improvável</td>
    <td>1</td>
    <td>Efeito não detectável no sistema</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Muito Baixa</td>
    <td>2</td>
    <td rowspan="3">Baixa severidade</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Pouco frequente</td>
    <td>3</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Baixa</td>
    <td>4</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Ocasional</td>
    <td>5</td>
    <td rowspan="2">Severidade moderada</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Moderada</td>
    <td>6</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Frequente</td>
    <td>7</td>
    <td rowspan="2">Severidade alta</td>
  </tr>
  <tr>
    <td>8</td>
    <td>Elevada</td>
    <td>8</td>
  </tr>
  <tr>
    <td>9</td>
    <td>Muito elevada</td>
    <td>9</td>
    <td rowspan="2">Severidade muito alta</td>
  </tr>
  <tr>
    <td>10</td>
    <td>Máxima</td>
    <td>10</td>
  </tr>
</table>

## Matriz FMEA 


|Severidade ↓ x Ocorrência →|1-3 (Baixa)|4-6 (Média)|7-10 (Alta)|
|:---:|:---:|:---:|:---:| 
|8-10 (Alta)|F07, F08, F15, F18|F01, F06, F11|-|
|5-7 (Média)|F04, F09, F10, F13, F14|F02, F05, F12, F16, F17, F19, F20|-|
|1-4 (Baixa)|F03|-|-|
