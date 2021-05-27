# Diagrama de Domínio

![Diagrama de Domínio](https://github.com/IgnacioPinedo/Projeto-DS-II/blob/main/Diagrama%20de%20Dominio.jpg)

Esse é nosso diagrama de Domínio aonde temos todas a nossa estrutura de dados que iremos usar no projeto e todas as suas interconexões.

# Diagrama de Caso de Uso

![Diagrama de Caso de Uso](https://github.com/IgnacioPinedo/Projeto-DS-II/blob/main/Diagrama%20de%20Caso%20de%20Uso.jpg)

Temos 4 casos de uso sendo eles: Fazer Pedido, Acompanhar Pedido e Cancelar Pedido (esses com o Cliente sendo o ator principal) e o Atualizar Pedido (esse com o Parceiro como ator principal e o Cliente como secundário). Em seguida vamos explicar com mais detalhes cada um deles.

# Diagramas de Sequência

## Diagrama de Sequência - Fazer Pedido

![Diagrama de Sequência - Fazer Pedido](https://github.com/IgnacioPinedo/Projeto-DS-II/blob/main/Diagrama%20de%20Sequencia%20-%20Fazer%20Pedido.jpg)

Neste primeiro diagrama de sequência, Fazer Pedido, é aonde o cliente faz um pedido no aplicativo. Iniciamos com o cliente entrando no aplicativo. Quando isso acontece, o aplicativo faz uma busca inicial no banco de dados pelos restaurantes próximos ao usuário e os disponibiliza para eles. Em seguida o cliente escolhe um restaurante e o aplicativo busca todos os cardapios disponiveis no momento e os disponibiliza para o usuário escolher um. Quando o usuário escolhe um cardapio, o aplicativo busca todos os itens daquele cardapios e os disponibiliza para o usuário. Com isso ele tem a opção de adicionar quais e quantos itens ele quiser. Com os itens adicionados, o usuário adiciona as suas informação de entrega e seus dados de pagamento. Quando o usuário confirma o seus dados, o aplicativo verifica as informações de pagamento, realiza o pagamento e avisa o parceiro para iniciar o preparo do pedido.

## Diagrama de Sequência - Acompanhar Pedido

![Diagrama de Sequência - Acompanhar Pedido](https://github.com/IgnacioPinedo/Projeto-DS-II/blob/main/Diagrama%20de%20Sequencia%20-%20Acompanhar%20Pedido.jpg)

No diagrama de sequência Acompanhar Pedido o cliente tem a opção de acompanhar o status do seu pedido. Ele entra no aplicativo e vai para a pagina de acompanhar pedidos. Nesse página, o aplicativo busca todos os pedidos em andamento do usuário e os disponibiliza para ele. Ao escolher um pedido para acompanhar o aplicativo busca todas as informações de atualização de pedido do pedido escolhido e os mostra para o usuário.

## Diagrama de Sequência - Cancelar Pedido

![Diagrama de Sequência - Cancelar Pedido](https://github.com/IgnacioPinedo/Projeto-DS-II/blob/main/Diagrama%20de%20Sequencia%20-%20Cancelar%20Pedido.jpg)

No diagrama de sequência Cancelar Pedido o cliente tem a opção de cancelar um pedido específico. Ele entra no aplicativo e vai para a pagina de cancelar pedidos. Nesse página, o aplicativo busca todos os pedidos em andamento do usuário e os disponibiliza para ele. Ao escolher um pedido para cancelar o aplicativo primeiramente verifica se é possível cancelar o pedido com base no status dele. Se sim, ele cancela o pedido no banco de dados, notificando o parceiro para cancelar o preparo, emite o estorno no cartão do cliente e por último mostra uma notificação para o cliente avisando que seu pedido foi cancelado e o pagamento estornado. Se o pedido não pode ser cancelado, o cliente apenas recebe uma notificação informando que seu pedido não pode ser cancelado e o motivo.

## Diagrama de Sequência - Atualizar Pedido

![Diagrama de Sequência - Atualizar Pedido](https://github.com/IgnacioPinedo/Projeto-DS-II/blob/main/Diagrama%20de%20Sequencia%20-%20Atualizar%20Pedido.jpg)

No diagrama de sequência Atualizar Pedido o parceiro irá atualizar um pedido específico com seu status atual. Ele entra no aplicativo e vai para a pagina de pedidos em andamento. Nesse página, o aplicativo busca todos os pedidos em andamento do parceiro e os disponibiliza para ele. Ao escolher um pedido para ataulizar, o aplicativo vai para uma página aonde tem uma caixa com os possíveis status do pedido e um caixa de texto para observações. O parceiro insere as informações necessárias e envia a atualização para o aplicativo. Neste processo o aplicativo atualiza o status do pedido e envia uma notificação para o cliente com o status do pedido.
