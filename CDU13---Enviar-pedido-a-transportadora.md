# CDU13 - Enviar pedido a transportadora

#### Aluno: Ye Wei Jiang
#### TIA: 41926293

<br>

## Protótipo de tela

A loja pode confirmar essa opção tanto na página "Suas vendas" quanto na página da venda específica de um produto.

![Tela de enviar pedido à transportadora opção 1](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU12%20-%20Aprovar%20pedido%20e%20CDU13%20-%20Enviar%20pedido%20a%20transportadora.png)
![Tela de enviar pedido à transportadora opção 2](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU14%20-%20Suporte.png)

<br>

## Fluxograma de negócio
![Fluxo enviar pedido a transportadora](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/13%20enviar%20pedido%20a%20transportadora.png)

---
<br>

## Especificação do caso de uso

<br> | CDU13 - Enviar pedido a transportadora
---|---
**Descrição** | A loja prepara o pedido do cliente (embala etc) e envia para a transportadora.
**Nível** | Objetivo loja
**Ator principal** | Loja
**Pré-condições** | Loja deve ter aprovado pedido do cliente.
**Pós-condições** | O pedido é encaminhado à transportadora. <br>O sistema altera o status do pedido e notifica o cliente dessa alteração. <br>A transportadora faz o pedido chegar ao cliente. <br>A loja recebe o pagamento pelo pedido.

<br>

---

### Fluxo principal
Ações da loja | Ações do sistema
--|--
(1) Loja separa e embala o produto do cliente; <br> (2) Loja envia o produto para a transportadora; <br> (3) Loja acessa o sistema e sinaliza que fez o envio; | (4) Sistema altera o status do pedido para “Entregue a transportadora”; <br> (5) Sistema notifica o usuário por email de que o produto foi entregue a transportadora e logo deverá chegar até ele;
|  |(6) Sistema aciona o sistema de pagamento para enviar o valor do pedido para a loja; <br> (7) Sistema notifica a loja por email de que o valor do pedido foi pago.

<br>

### Fluxos alternativos

<br>

---

## Diagrama de Sequência Inicial
![diagrama de sequencia inicial Enviar pedido a transportadora](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagrama%20de%20sequencia/13%20enviar%20pedido%20a%20transportadora.png)

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU12---Aprovar-pedido) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU14---Atender-cliente)

