# CDU16 - Denunciar cliente

#### Aluno: Ye Wei Jiang
#### TIA: 41926293

<br>

## Protótipo de tela

![Tela de denunciar cliente](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU16%20-%20Denunciar%20cliente.png)

<br>

## Fluxograma de negócio
![Fluxo receber devolução](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/16%20denunciar%20cliente.png)

---
<br>

## Especificação do caso de uso

<br> | CDU16 - Denunciar cliente
---|---
**Descrição** | Caso, em uma devolução de pedido, a loja devolva a quantia paga pelo <br>cliente mas o cliente não devolva o produto.
**Nível** | Objetivo loja
**Ator principal** | Loja
**Pré-condições** | Em uma situação de devolução de pedido, a loja devolveu o pagamento, <br>mas o cliente não enviou o produto de volta.
**Pós-condições** | O cliente que não seguiu a política é excluído da plataforma. <br>O administrador do sistema reembolsa a loja pelo prejuízo.

<br>

---

### Fluxo principal
Ações da loja | Ações do sistema | Ações do administrdor do sistema
--|--|--
(1) Loja acessa a página do pedido com problema; <br> (2) Loja informa o motivo e denuncia cliente; <br> | (3) Administrador do sistema consulta transportadora para analisar o status da devolução; <br> (4) Administrador do sistema exclui cliente da plataforma; <br> (5) Administrador do sistema aciona o sistema de pagamento para reembolsar loja; | (6) Sistema de pagamento envia o dinheiro do prejuízo para a loja.

<br>

### Fluxos alternativos
- Cliente enviou o pedido de volta

<br>

---

## Diagrama de Sequência Inicial
![diagrama de sequencia inicial Denunciar cliente](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagrama%20de%20sequencia/16%20denunciar%20cliente.png)

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU15---Devolver-dinheiro) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU17---Remover-cliente)
