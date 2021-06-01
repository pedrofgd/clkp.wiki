# CDU10 - Cadastrar produto

#### Aluno: Ye Wei Jiang
#### TIA: 41926293

<br>

## Protótipo de tela

![Tela de cadastrar produto](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU10%20-%20Cadastrar%20produto.png)

<br>

## Fluxograma de negócio
![Fluxo cadastrar produto](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/10%20cadastrar%20produto.png)

---
<br>

## Especificação do caso de uso

<br> | CDU10 - Cadastrar produto
---|---
**Descrição** | A loja adicionar um produto para ser exibido e comercializado na CLKP.
**Nível** | Objetivo loja
**Ator principal** | Loja
**Pré-condições** | A loja precisa ter cadastro.<br>Loja precisa ter sido aprovada para vender produtos na plataforma. <br>A loja precisa estar logada.
**Pós-condições** | O produto é adicionado ao catálogo da loja.

<br>

---

### Fluxo principal
Ações da loja | Ações do sistema
--|--
(1) Loja acessa a página de cadastro de produtos; <br> (3) Loja adiciona informações sobre o produto (nome, preço, descrição, quantidade disponível, formas de pagamentos aceitas, parcelas disponiveis, imagem); <br> (4) Loja confirma a adição do produto; <br> | (2) Sistema exibe formulário; <br> (5) Sistema adiciona produto ao catálogo da loja; <br> (6) Sistema notifica a loja de que o cadastro foi realizado com sucesso.

<br>

### Fluxos alternativos
#### 5a. Informações sobre o produto faltando
Ações da loja | Ações do sistema
--|--
 <br> | (1) Sistema informa para a loja o campo que está faltando e pede o preenchimento;
 (2) cliente preenche o campo vazio e confirma a adição do produto;|<br>   
 <br> | (3) Volta para o passo 5 do fluxo principal;
<br>

---

## Diagrama de Sequência Inicial
![diagrama de sequencia inicial cadastrar produto](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagrama%20de%20sequencia/10%20cadastrar%20produto%20inicial.png)
<br>

---

## Diagrama de Sequência Final
![diagrama de sequencia final cadastrar produto](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagrama%20de%20sequencia/10%20cadastrar%20produto%20final.png)
<br>
---

## Diagrama de Classe de Projeto
![Diagrama de Classe de Projeto cadastrar produto](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/10%20cadastrar%20produto%20diagrama%20de%20Classes%20de%20Projeto.png)

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU09---Criar-conta-loja) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU11---Remover-ou-bloquear-produto)

<br><br>
