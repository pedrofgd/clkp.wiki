# CDU16 - Denunciar cliente

#### Aluno: Ye Wei Jiang
#### TIA: 41926293

<br>

## Protótipo de tela

![Tela de devolver dinheiro](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU16%20-%20Denunciar%20cliente.png)

<br>

## Fluxograma de negócio
![Fluxo receber devolução](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/16%20denunciar%20cliente.png)

---
<br>

## Especificação do caso de uso

<br> | CDU15 - Receber devolução / Devolver dinheiro
---|---
**Descrição** | Caso, em uma devolução de pedido, a loja devolva a quantia paga pelo cliente mas o cliente não devolva o produto.
**Nível** | Objetivo loja
**Ator principal** | Loja
**Pré-condições** | Em uma situação de devolução de pedido, a loja devolveu o pagamento, mas o cliente não enviou o produto de volta.
**Pós-condições** | O cliente que não seguiu a política é excluído da plataforma. O administrador do sistema reembolsa a loja pelo prejuízo.

<br>

---

### Fluxo principal
Ações da loja | Ações do sistema | Ações do cliente
--|--|--
(2) Loja invoca o sistema de pagamento para devolver o dinheiro; <br> (5) Loja recebe o produto de volta. | (1) Sistema notifica a loja da necessidade de devolução; <br> (3) Sistema de pagamento envia o dinheiro para o cliente; | (4) Cliente envia o produto de volta;

<br>

### Fluxos alternativos
- Cliente não envia o produt ode volta
- Produto devolvido com problemas


[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU15---Devolver-dinheiro) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU16---Remover-cliente)
