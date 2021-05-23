# CDU12 - Aprovar pedido

#### Aluno: Ye Wei Jiang
#### TIA: 41926293

<br>

## Protótipo de tela

![Tela de aprovar pedidos](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU12%20-%20Aprovar%20pedido%20e%20CDU13%20-%20Enviar%20pedido%20a%20transportadora.png)

<br>

## Fluxograma de negócio
![Fluxo aprovar pedido](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/12%20aprovar%20pedido.png)

---
<br>

## Especificação do caso de uso

<br> | CDU12 - Aprovar pedido
---|---
**Descrição** | A loja confirma que o pedido foi recebido e que estará <br>preparando e logo enviará para a transportadora.
**Nível** | Objetivo loja
**Ator principal** | Loja
**Pré-condições** | Cliente precisa ter efetuado compra e o pagamento precisa ser efetivado. <br>Loja precisa estar logada no sistema.
**Pós-condições** | Loja confirma que recebeu o pedido e enviará a transportadora. <br>Sistema altera o status do pedido e notifica o cliente dessa alteração.

<br>

---

### Fluxo principal
Ações da loja | Ações do sistema
--|--
(2) Loja confirma que o produto será enviado; | (1) Sistema notifica a loja de que um cliente fez um pedido; <br> (3) Sistema atualiza status do pedido para “Pedido recebido”; <br> (4) Sistema notifica o cliente por email da alteração do status.


<br>

### Fluxos alternativos
#### 2a. Loja não aprova o pedido

<br>

---

## Diagrama de Sequência Inicial
![diagrama de sequencia inicial cadastrar produto](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagrama%20de%20sequencia/12%20aprovar%20pedido.png)

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU11---Remover-ou-bloquear-produto) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU13---Enviar-pedido-a-transportadora)

