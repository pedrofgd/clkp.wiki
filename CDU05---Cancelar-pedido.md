# CDU05 - Cancelar pedido

**Aluno:** Pedro Figueiredo Dias <br>
**TIA:** 41990455

<br>

## Protótipo de tela

Cancelar pedido é uma opção que aparece na tela de "Acompanhar pedido" **somente quando o status é inferior à "Pedido recebido"**, porque depois que a loja envia à transportadora não é mais possível cancelar.

![Tela de cancelar pedido](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU05%20-%20Cancelar%20pedido.png)

<br>


## Diagrama de sequência inicial

![Diagrama de sequência de Efetuar compra](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/diagrama-de-sequencia-05-cancelar-pedido.png)

## Fluxograma de negócio
![Fluxo cancelar pedido](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/5%20cancelar%20pedido.png)

---
<br>

## Especificação do caso de uso

<br> | CDU05 - Cancelar pedido
---|---
**Descrição** | Por qualquer motivo o cliente decide cancelar a entrega do pedido
**Nível** | Objetivo do cliente
**Ator principal** | Cliente
**Pré-condições** | O status do pedido deve estar, no máximo, no estágio “Pedido recebido”.
**Pós-condições** | O pedido é cancelado.

<br>

### Fluxo principal
Ações do **cliente** | Ações do **sistema** | Ações da loja
--|--|--
(1) Cliente acessa a página de acompanhar pedido; <br> (2) Cliente cancela o pedido; | (3) Sistema duda status do pedido para cancelado; <br> (4) Sistema notifica a loja de que o pedido foi cancelado; | (5) Loja para de preparar o produto;
<br> | (6) Sistema aciona o sistema de pagamento para que efetue o estorno para o cliente; <br> (7) Sistema de pagamento envia o estorno para o cliente; <br> (8) Sistema notifica o cliente por email de que o estorno foi realizado.


<br>

### Fluxos alternativos
-

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU04---Acompanhar-pedido) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU06---Devolver-produto)

<br><br>