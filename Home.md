# Wiki de Suporte-Técnico

Esta wiki tem como objetivo documentar de forma estruturada todos os processos de negócios de um suporte técnico de TI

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

### Modelo de processo de software
Adotaremos o Modelo de Processo em Cascata para a organização e desenvolvimento do projeto.

O Modelo Cascata foi escolhido porque os requisitos do software estão claramente definidos e são considerados estáveis, tendo pouca necessidade de revisões ao longo do desenvolvimento. Dessa forma, a abordagem sequencial e estruturada garante que cada fase seja concluída antes do início da próxima, o que facilita o planejamento e a documentação do projeto.

### Impacto dos Stakeholders
Os stakeholders do software são principalmente os clientes e investidores, pois ambos desempenham um papel fundamental na continuidade e crescimento do negócio.

Os clientes, que utilizam a plataforma para solicitar suporte técnico e resolver problemas de TI, dependem diretamente da eficiência, confiabilidade e usabilidade do sistema. Um software bem estruturado garante uma experiência positiva, reduzindo o tempo de espera para atendimento, otimizando a resolução de chamados e melhorando a comunicação com os técnicos.

Os investidores, por sua vez, estão interessados no desempenho financeiro e na reputação da empresa no mercado. A qualidade do software impacta diretamente na satisfação dos clientes, influenciando taxas de retenção, novos contratos e expansão dos serviços oferecidos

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


### Regras de negócio

### Protótipos

### Histórias de usuário

### Ponto de Vista do Usuário:
- "Quero acessar um portal de autoatendimento com soluções comuns para que eu possa resolver pequenos problemas sem precisar abrir um chamado."
- "Quero ter acesso a um suporte emergencial 24/7 para que problemas críticos sejam resolvidos rapidamente."

### Ponto de Vista do Técnico:
- "Quero acessar remotamente os dispositivos dos clientes para resolver problemas sem precisar estar fisicamente no local."
- "Quero documentar soluções para problemas recorrentes para que outros técnicos e usuários possam resolver questões sem abrir chamados."
- "Quero encaminhar chamados mais complexos para o suporte especializado para garantir que o problema seja resolvido corretamente."
- "Quero poder trocar mensagens com o cliente, tanto em casos remotos com o presenciais."

### Ponto de Vista do Gestor:
- "Quero a criação automática de relatórios de chamados atendidos para analisar a eficiência da equipe de suporte."

