# Padrões de projeto

## Os padrões de projeto escolhidos foram:

1. **Arquitetura orientada a serviços**: A criação de múltiplos serviços na aplicação é interessante neste contexto uma vez que, ao desacoplar os módulos, é possível definir uma stack e protocolos diferentes que façam sentido no contexto. Por exemplo, é possível escolher um protocolo SOAP para a integração com a api de pagamentos, enquanto para módulo de solicitações, é razoável seguir com uma API rest e talvez uma linguagem e framework mais performática para lidar com os usuários concorrentes, assim como no módulo de chat é razoável seguir com um web socket para uma comunicação bi direcional e em tempo real.

2. **Arquitetura de repositório**: A separação de uma camada de repositórios com múltiplas implementações é importante para separar as chamadas do banco de dados da lógica de negócios. Em um futuro que haja a necessidade da troca do provider do banco de dados, por exemplo, basta alterar as implementações dos métodos das queries e operações de escrita. Os métodos ainda continuarão sendo chamados nas camadas de negócios, mas nenhuma regra ou código precisará ser alterado nessa camada.

3. **3 camadas**: Esse padrão de projeto já contempla os dois anteriores, a separação da aplicação em camadas de apresentação (front-end, interação com usuário), serviços (regras de negócio) e repositórios (acesso ao banco) contribuem para uma escalabilidade maior, e o desacoplamento permite mudanças que não necessariamente afetem toda a aplicação. 

![image](https://github.com/user-attachments/assets/ce31538a-152e-4d37-8b51-563b07966545)

