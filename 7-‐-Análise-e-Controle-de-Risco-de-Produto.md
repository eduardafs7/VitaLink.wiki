# TABELA FMEA # 

|Código|Função|Modo de Falha|Efeito da Falha|Causa da Falha|S(Severidade)|O(Ocorrência)|D(Detecção)|RPN(Número de Prioridade de Risco)|Ações Recomendadas|
|:---:|:---:|:---:|:---:| :---:| :---:| :---:| :---:| :---:| :---:|
|FM01|Permitir CPF duplicado|Dados incoerentes|Falha na validação|Falha na validação|8|4|3|93|Validar unicidade|
|FM02|Cadastro de paciente|Salvar paciente sem campos obrigatórios|Salvar paciente sem campos obrigatórios|Falha de validação|7|4|3|84|Testes de campos obrigatórios|
|FM03|Vincular familiar|Permitir mais de 5 familiares|Violação RN02|Regra não aplicada|6|4|3|72|Teste de limite|
|FM04|Vincular familiar|Familiar não vinculado corretamente|Acesso indisponível|Erro de persistência|7|3|4|84|Teste de banco|
|FM05|Vincular familiar|E-mail de acesso não enviado|Familiar sem acesso|Falha notificação|5|5|5|125|Teste de envio|
|FM06|Login|Usuário válido não consegue acessar|Bloqueio de uso|Erro autenticação|8|4|3|96|Testes de login|
|FM07|Login|Usuário inválido consegue acessar|Vazamento de dados|Falha segurança|10|2|5|100|Teste de autenticação|
|FM08|Controle de acesso|Familiar vê paciente não vinculado|Violação LGPD|Falha autorização|10|2|6|120|Teste de permissão|
|FM09|Consultas|Consultas não exibidas|Perda de informação|Erro consulta banco|7|3|4|84|Teste funcional|
|FM10|Consultas|Consulta exibida com dados errados|Decisão incorreta|Dados inconsistentes|8|3|4|96|Validação de dados|
|FM11|Agendamento|Solicitação não registrada|Consulta perdida|Erro gravação|8|4|4|128|Teste de persistência|
|FM12|Agendamento|Status não muda para confirmado|Informação incorreta|Falha workflow|7|4|4|112|Teste de fluxo|
|FM13|Cancelamento|Permitir cancelar após 24h|Violação RN06|Regra incorreta|7|3|3|63|Teste de regra|
|FM14|Cancelamento|Não registrar cancelamento em log|Falta de rastreabilidade|Falha auditoria|8|3|5|120|Teste de log|
|FM15|Exames|Exame não liberado aparece visível|Vazamento de dados médicos|Falha autorização|10|2|6|120|Teste de acesso|
|FM16|Exames|Exame liberado não aparece|Informação indisponível|Erro atualização|7|4|4|112|Teste de visualização|
|FM17|Notificações|Lembrete não enviado|Falta de acompanhamento|Falha agendamento|5|5|5|125|Teste automatizado|
|FM18|Notificações|Notificação enviada para familiar errado|Exposição de dados|Falha vínculo|10|2|6|120|Teste de destinatário|
|FM19|Histórico de ações|Log não registra ações|Perda de auditoria|Falha persistência|8|3|5|120|Teste de auditoria|
|FM20|Dashboard|Informações resumidas incorretas|Usuário mal informado|Erro agregação|6|4|4|96|Teste de dashboard|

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
|8-10 (Alta)|FM07, FM08, FM15, FM18|FM01, FM06, FM11|-|
|5-7 (Média)|FM04, FM09, FM10, FM13, FM14|FM02, FM05, FM12, FM16, FM17, FM19, FM20|-|
|1-4 (Baixa)|FM03|-|-|