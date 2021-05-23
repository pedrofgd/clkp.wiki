# CDU15 - Receber devolução / Devolver dinheiro

#### Aluno: Ye Wei Jiang
#### TIA: 41926293

<br>

## Protótipo de tela

![Tela de devolver dinheiro](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU15%20-%20Devolver%20dinheiro.png)

<br>

## Fluxograma de negócio
![Fluxo receber devolução](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/15%20devolver%20dinheiro.png)

---
<br>

## Especificação do caso de uso

<br> | CDU15 - Receber devolução / Devolver dinheiro
---|---
**Descrição** | Caso em que o cliente deseja devolver o produto recebido.
**Nível** | Objetivo loja
**Ator principal** | Loja
**Pré-condições** | O cliente deve ter solicitado a devolução do produto. <br>O sistema deve ter aceito a solicitação do cliente.
**Pós-condições** | O cliente recebe seu dinheiro de volta. <br>A loja recebe o produto de volta.

<br>

---

### Fluxo principal
Ações da loja | Ações do sistema | Ações do cliente | Ações do serviço de pagamento
--|--|--|--
(2) Loja aceita a devolução; | (1) Sistema notifica a loja da necessidade de devolução; <br> (3) Sistema pede a cliente devolver o produto; | (4) Cliente envia o produto de volta; | 
(7) Loja recebe o produto de volta|(5) Sistema invoca o sistema de pagamento para devolver o dinheiro|  |(6) Sistema de pagamento envia o dinheiro para o cliente

|
<br>

### Fluxos alternativos
- Cliente não envia o produt ode volta
- Produto devolvido com problemas

<br>

---

## Diagrama de Sequência Inicial
![diagrama de sequencia inicial Devolver dinheiro](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagrama%20de%20sequencia/15%20devolver%20dinheiro.png)

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU14---Atender-cliente) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU16---Denunciar-cliente)
