# CDU06 - Devolver produto

**Aluno:** Pedro Figueiredo Dias <br>
**TIA:** 41990455

<br>

## Protótipo de tela

"Solicitar devolução" é uma opção que aparece na tela de "Acompanhar pedido" **somente depois que o status do pedido é "Entregue"**, pois não é possível que o cliente devolva algo que ele ainda não recebeu.

![Tela de devolver pedido](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU06%20-%20Devolver%20produto.png)

<br>

## Diagrama de sequência inicial

![Diagrama de sequência de Efetuar compra](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/diagrama-de-sequencia-06-devolver-produto.png)


## Fluxograma de negócio
![Fluxo devolver produto](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/6%20devolver%20produto.png)

---
<br>

## Especificação do caso de uso

<br> | CDU06 - Devolver produto
---|---
**Descrição** | Caso o produto venha com defeito ou qualquer outra situação que se encaixa<br> na política de devolução, o cliente pode solicitar a devolução e receber seu dinheiro de volta.
**Nível** | Objetivo do cliente
**Ator principal** | Cliente
**Pré-condições** | O cliente deve ter recebido ao menos um produto. <br>O prazo para devolver um produto deve estar de acordo com o especificado pela<br> loja na descrição do produto e seguir as políticas de devolução da loja.
**Pós-condições** | O cliente envia de volta para a loja o produto e recebe seu dinheiro de volta.

<br>

### Fluxo principal
Ações do **cliente** | Ações do sistma | Ações do **administrador do sistema** | Ações da loja
--|--|--|--
(1) Cliente acessa página de devolver produto; <br> (2) Cliente seleciona o produto que deseja devolver; <br> (3) Cliente informa o motivo da devolução; <br> (4) Cliente solicita devolução | <br> | (5) Administrador do sistema avalia a solicitação do cliente; | <br>
<br> | (6) Sistema notifica a loja de que o pedido que será devolvido; | <br> | (7) Loja aceita a devolução;
(8) Cliente envia pedido de volta para a loja; | (9) Sistema aciona o sistema de pagamento para que devolva dinheiro ao cliente; <br> (10) Sistema de pagamento efetua o estorno para o cliente; <br> (11) Sistema notifica o cliente por email de que o estorno foi realizado. | <br> | 

<br>

### Fluxos alternativos
-

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU05---Cancelar-pedido) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU07---Avaliar-experiencia)

<br><br>