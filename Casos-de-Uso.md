## Casos de uso

![Casos de USO (1)](https://github.com/user-attachments/assets/c42a5506-5edf-4ff0-a95d-3581b9b8232a)


## Especificações dos casos de uso

### UC-01: Abrir chamado

Função:
Processo em que o cliente passa para realizar a abertura de um chamado.

- Pré-condições:
1. O cliente deve estar autenticado no sistema.

- Atores:
1. Cliente

- Fluxo Principal:
1. O cliente acessa a funcionalidade de abertura de chamado.
2. O sistema exibe o formulário para preenchimento.
3. O cliente preenche o formulário com as informações do problema.
4. O cliente confirma o chamado. 
5. O sistema registra o chamado e envia para a esteira do atendente.
6. O sistema notifica o cliente que seu chamado foi publicado.

- Pós-condições:
1. O chamado fica disponível para consulta e triagem.

### UC-02: Consultar chamado

Função:
Processo para o usuário visualizar o andamento dos chamados que abriu ou que está sob sua responsabilidade de atendimento.

- Pré condições:
1. O usuário deve estar autenticado no sistema.
2. O chamado deve existir no sistema.

- Atores 
1. Cliente.
2. Atendente.
3. Técnico.

- Fluxo principal:
1. O usuário informa o número do atendimento que deseja consultar
2. O sistema exibe as informações relevantes do atendimento como o status, descrição do problema, anexos e histórico de conversas.

- Fluxo alternativo:
1. O usuário escolhe um dos chamados recentes sob seu nome disponíveis na página inicial.
2. O sistema exibe as informações relevantes do atendimento como o status, descrição do problema, anexos e histórico de conversas.

### UC-03: Triar solicitação

Função:
Processo para categorizar os atendimentos e organizar as solicitações na esteira por categoria de natureza de chamado e prioridade.

- Pré condições:
1. O atendente deve estar autenticado no sistema.

- Atores 
1. Atendente

- Fluxo principal:
1. O atendente acessa a lista de chamados pendentes de triagem.
2. O sistema exibe a lista de chamados a serem triados.
3. O atendente seleciona um chamado.
4. O sistema exibe os detalhes do chamado.
5. O atendente classifica o chamado.
6. O atendente confirma a triagem.
7. O sistema atualiza o status do chamado para "Em análise".

- Fluxo alternativo:
1. O atendente acessa a lista de chamados pendentes de triagem.
2. O sistema exibe a lista de chamados a serem triados.
3. O atendente seleciona um chamado.
4. O sistema exibe os detalhes do chamado.
5. O atendente sente que faltam informações ou existem pendências para evoluir o chamado.
7. O atendente envia mensagens para o cliente a fim de resolver as pendências.
8. Assim que resolvido, o atendente confirma a triagem
9. O sistema atualiza o status do chamado para "Em análise".

- Pós-condições:
1. O chamado é atualizado com as informações de classificação.
2. O chamado é direcionado para a área técnica apropriada.

### UC-04 Atender chamado

- Atores:
1. Técnico remoto

- Função: 
Este caso de uso permite que um técnico registre o atendimento de um chamado técnico.

- Pré condições:
1. O técnico deve estar autenticado no sistema.
2. O chamado deve estar designado para o técnico.

1. O técnico acessa a lista de chamados designados.
2. O sistema exibe a lista de chamados.
3. O técnico seleciona o chamado a ser atendido.
4. O sistema exibe os detalhes do chamado.
5. O técnico registra as ações realizadas e a solução implementada.
6. O técnico atualiza o status do chamado.
7. O sistema registra o atendimento realizado.

Fluxos alternativos:

1. O técnico acessa a lista de chamados designados.
2. O sistema exibe a lista de chamados.
3. O técnico seleciona o chamado a ser atendido.
4. O sistema exibe os detalhes do chamado.
5. O técnico identifica que o problema deve ser escalado para um atendimento presencial.
6. O técnico escala o chamado para um técnico de campo.
7. O técnico atualiza o status do chamado, que volta para ser triado com as novas informações coletadas.
8. Após nova triagem e agendamento, o técnico de campo atua na solução.
9. O técnico coleta a assinatura do cliente.
10. O técnico atualiza o status do chamado.
11. O sistema registra o atendimento realizado.

- Pós-condições:
1. O chamado é atualizado com as informações do atendimento.
2. O cliente é notificado sobre o andamento do chamado.

### UC-05 Atender chamado presencial

- Atores:
1. Técnico de campo

- Função: 
Este caso de uso permite que um técnico atenda e registre um atendimento presencial.

- Pré condições:
1. O chamado deve ser classificado como presencial.
2. A visita deve ter sido agendada.

1. O técnico aplica a solução presencialmente.
2. O técnico coleta a assinatura do cliente e registra na aplicação.
3. O técnico atualiza o status do chamado e documenta a ação executada.
4. O sistema registra o atendimento realizado.

- Pós-condições:
1. O chamado é atualizado com as informações do atendimento.

### UC-06 Negociar plano

- Atores:
1. Administrador
2. Cliente

- Função: 
Este caso de uso permite que um administrador e um cliente negociem um plano de serviço adequado para o uso do cliente.

- Pré condições:
1. O administrador e o cliente devem estar identificados no sistema.

- Fluxo principal:

1. O cliente solicita a negociação de um plano.
2. O sistema notifica um administrador disponível.
3. O administrador acessa as informações do cliente.
4. O sistema exibe os planos disponíveis e o histórico do cliente.
5. O administrador apresenta as opções de planos ao cliente.
6. O cliente seleciona um plano ou faz uma contraproposta.
7. O administrador registra o acordo final.
8. O sistema atualiza o contrato do cliente.

- Fluxos alternativos:
1. O cliente solicita a negociação de um plano.
2. O sistema notifica um administrador disponível.
3. O administrador acessa as informações do cliente.
4. O sistema exibe os planos disponíveis e o histórico do cliente.
5. O administrador apresenta as opções de planos ao cliente.
6. O cliente discorda das opções apresentadas mesmo após negociações.
7. O administrador registra o motivo da falha na negociação.
8. O sistema atualiza o contrato do cliente.

Pós-condições:
1. O plano do cliente é atualizado conforme negociação.
2. O histórico de negociação é registrado.

### UC-07: Cancelar serviço

- Atores:
1. Cliente

- Função: Caso de uso que habilita o usuário a cancelar os seus serviços contratados pela plataforma.

- Pré-condições:

1. O cliente deve estar identificado no sistema.
2. O cliente deve possuir pelo menos um serviço ativo.

- Fluxo principal:
1. O cliente acessa a opção de cancelamento de serviço.
2. O sistema exibe os serviços ativos do cliente.
3. O cliente seleciona o serviço que deseja cancelar.
4. O cliente informa o motivo do cancelamento.
5. O sistema apresenta as condições de cancelamento.
6. O cliente confirma o cancelamento.
7. O sistema registra a solicitação de cancelamento e informa o prazo de reembolso.

- Pós-condições:

1. O serviço é marcado para cancelamento conforme política contratual.
2. Uma notificação é enviada para as áreas responsáveis.

### UC-08: Consultar resultados do NPS

- Ator:
1. Lideranças

Função: 
Este caso de uso permite que lideranças consultem métricas de satisfação dos clientes através do NPS.

- Pré-condições:
1. O líder deve estar autenticado no sistema.
2. Devem existir dados suficientes para geração das métricas.
3. O líder deve ter acesso ao e-mail de seu cadastro

- Fluxo principal:
1. O sistema periodicamente envia o relatório de forma automática para o e-mail de cadastro do líder.
2. O líder acessa o seu e-mail e consulta os relatórios para a tomada de decisões.
