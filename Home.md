# Wiki de Suporte-Técnico

Está wiki documenta todos os processos de negócios de um suporte técnico 

# TecnoHelp

## Processos de Negócios
1. [Cadastro](Cadastro)
2. [Solicitação](Solicitação)
3. [Venda](Venda)
3. [Atendimento](Atendimento)
4. [Faturamento](Faturamento)
5. [Cancelamento](Cancelamento)
6. [Avaliação](Avaliação)
7. [Avaliação-NPS](Avaliação-NPS)

## Requisitos de Software e Protótipos

### Protótipos
[Protótipos](Protótipos)

### Modelo de processo de software
Utilizaremos o sistema de cascata para a organização do projeto. 

Optamos pelo modelo em cascata para a organização do projeto, pois os requisitos do software estão claramente definidos e apresentam baixa probabilidade de alterações. Esse modelo permite uma abordagem estruturada e sequencial, garantindo um desenvolvimento mais previsível e controlado.

### Impacto dos Stakeholders
Os stakeholders do software seriam focados nos clientes e investidores. Como os stakeholders são majoritariamente clientes que utilizam do serviço, a produtividade e a qualidade do funcionamento da plataforma impacta diretamente na relação com a empresa e, consequentemente, com os investidores.

### Coleta de requisitos
Para a coleta de requisitos, a técnica principal seria a etnografia. Um time de analistas observando e vivenciando um dia de trabalho em um cliente traria informações valiosas que permitiria mapear os pontos do processo que mais ocasionam falhas técnicas nos dispositivos, permitindo que o fluxo da aplicação se adeque as formas de trabalho da empresa.

### Requisitos funcionais
- RF01: O usuário deve ser capaz de se cadastrar na plataforma.
- RF02: O usuário deve ser capaz de se autenticar e acessar a plataforma.
- RF03: O usuário deve ser capaz de solicitar um atendimento.
- RF04: O usuário deve ser capaz de pagar pelos serviços online e escolher diferentes meios de pagamento (Boleto, Pix, Cartão de crédito)
- RF05: O sistema deve disponibilizar um meio de comunicação com um analista comercial para tirar eventuais dúvidas e entender as necessidades do cliente.
- RF06: O atendente deve ser capaz de categorizar as solicitações de atendimento para facilitar a visualização geral.
- RF07: O sistema deve ser capaz de gerar faturas para o usuário e enviar por e-mail.
- RF08: O sistema deve integrar uma API externa de pagamentos para gerenciar e validar as transações.


### Requisitos não  funcionais 
- RNF01: O Sistema deve ser de alta disponibilidade, com uptime de 99.9% e recuperação em até 15 minutos após falhas. Deve implementar redundância geográfica para evitar perdas de dados ou downtimes longos. 
- RNF02: O Sistema deve suportar no mínimo 500 usuários em atendimentos simultâneos, com tempo médio de resposta menor que 2 segundos, tanto em requisições comuns como em comunicações via chat.
- RNF03: O sistema deve implementar criptografia de ponta a ponta para dados sensíveis, disponibilizar autenticação multi-fator para acesso administrativo e de funcionários do suporte, e estar em conformidade com LGPD para proteção de dados dos usuários.

### Regras de negócio

- RN01: A senha do usuário deve conter no mínimo 8 caracteres, incluindo letras, números e caracteres especiais.
- RN02: O usuário terá um período de bloqueio temporário após 3 tentativas falhas de login.
- RN03: As solicitações de atendimento devem ser categorizadas em: alta, média ou baixa prioridade.
- RN04: As solicitações de alta prioridade devem ter início de atendimento em até 2 horas.
- RN05: As solicitações de média prioridade devem ter início de atendimento em até 6 horas.
- RN06: As solicitações de baixa prioridade devem ter início de atendimento em até 12 horas.
- RN07: O tempo máximo de espera para comunicação com um analista comercial deve ser de 10 minutos.
- RN08: Atendimentos não finalizados devem ser retomados pelo mesmo atendente quando possível.
- RN09: Todo atendimento deve ser avaliado pelo cliente ao final do serviço.
- RN10: Casos não resolvidos em 72 horas devem ser escalados para um nível superior de atendimento.
- RN11: Manutenções programadas devem ser comunicadas com no mínimo 72 horas de antecedência.
- RN12: Devera ser realizado backup's parciais diariamente e backup's completos mensalmente.
- RN13: Planos de contingência devem ser ativados automaticamente em caso de indisponibilidade superior a 15 minutos.
- RN14: Tecnicos deveram preencher um relatorio, apos a finalização do chamado, descrevendo qual era o chamado, o problema, o metodo e a solução. 

### Histórias de usuário

### Ponto de Vista do Cliente:
- "Quero acessar um portal de autoatendimento com soluções comuns para que eu possa resolver pequenos problemas sem precisar abrir um chamado."
- "Quero ter acesso a um suporte emergencial 24/7 para que problemas críticos sejam resolvidos rapidamente."

### Ponto de Vista do Tecnico:
- "Quero acessar remotamente os dispositivos dos clientes para resolver problemas sem precisar estar fisicamente no local."
- "Quero documentar soluções para problemas recorrentes para que outros técnicos e usuários possam resolver questões sem abrir chamados."
- "Quero encaminhar chamados mais complexos para o suporte especializado para garantir que o problema seja resolvido corretamente."
- "Quero poder trocar mensagens com o cliente, tanto em casos remotos com o presenciais."

### Ponto de Vista do Gestor:
- "Quero a criação automatica de relatórios de chamados atendidos para analisar a eficiência da equipe de suporte."

[Especificações de casos de uso](Especificações de casos de uso)
## Especificações de casos de uso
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

### UC-07: Consultar resultados do NPS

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
