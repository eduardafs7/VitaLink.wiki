Com base no modelo ISO 25010, o presente Plano de Qualidade define os atributos de qualidade necessários para o sistema VitaLink e metodologia para validação do índice obtido. 

## 1. Atributos de Qualidade Relevantes

| Atributo | Sub-característica | Justificativa | Meta | 
|---|---|---|---| 
| Adequação Funcional | Completude funcional | Garantir que o sistema contemple todas as funcionalidades essenciais, como cadastro de pacientes, vínculo de familiares, consultas e exames. | 100% das Histórias de Usuário implementadas.
| Eficiência de Desempenho | Comportamento temporal | Assegurar respostas rápidas no carregamento de páginas e execução das operações do sistema. | Carregamento de páginas < 2s.
| Capacidade de Interação | Proteção contra erros do usuário | prevenir erros como preenchimento incorreto ou ações indevidas. | 0 ocorrências de dados corrompidos por erro de input (validação via Front e Back-end)
| Capacidade de Interação | Inclusão | Atender diferentes perfis de usuários, incluindo idosos, familiares e pessoas com diferentes níveis de familiaridade tecnológica. | Pontuação mínima de 80 no Google Lighthouse
| Compatibilidade | Interoperabilidade | Garantir a comunicação correta entre os front-ends do sistema e o servidor por meio da API, assegurando troca consistente de dados e funcionamento integrado. | 100% de sucesso nas integrações de endpoints documentados no Postman
| Confiabilidade | Disponibilidade | Manter o sistema disponível para familiares e clínicas utilizarem. | Disponibilidade de 99,5%
| Segurança | Confidencialidade | Proteger dados sensíveis de saúde, exames, consultas e informações pessoais dos pacientes. | Familiares visualizam apenas seus respectivos pacientes (RN01)
| Segurança | Integridade | Assegurar que dados de pacientes e familiares, agendamentos e históricos não sejam alterados indevidamente. | 100% das ações críticas registradas em Log.
| Manutenibilidade | Modificabilidade | Permitir correções e melhorias futuras sem comprometer outras funcionalidades do sistema. | Cobertura de testes unitários > 70% para facilitar refatoração.
| Manutenibilidade | Testabilidade | Facilitar a criação e execução de testes. | Existência de scripts de testes automatizados

<br>


## 2. Metodologia para Validação

### 2.1 Descrição de Métricas

* Taxa de Cobertura de Código: Percentual de linhas de código testadas.

* **Tempo de resposta:** Medição do tempo necessário para o carregamento de informações e resposta do servidor.

* **Nível de Acessibilidade:** Avaliação da facilidade de uso da interface por diferentes perfis de usuários.

* **Integridade:** Verificação da segurança e do isolamento das informações entre diferentes usuários.

<br>

### 2.2 Ferramentas e Procedimentos de Medição

* Jest: Gerará relatórios automáticos indicando se atingimos a meta de 70% do código testado, garantindo que a lógica do sistema foi validada.

* Postman: Serão feitos testes para garantir que as APIs enviem e recebam dados corretamente. Validará se o servidor responde em menos de 2s e se bloqueia acessos de familiares a dados de outros pacientes.

* Google Lighthouse: A ferramenta avaliará o tempo de carregamento visual da interface e se ela atende aos padrões de uso para diferentes perfis de usuários.

* Logs e Banco de Dados: Será verificado se cada ação crítica, como um novo agendamento, por exemplo, gera um registro correspondente no banco de dados.
