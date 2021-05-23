# CDU02 - Criar conta cliente

**Aluno:** Pedro Figueiredo Dias <br>
**TIA:** 41990455

<br>

## Protótipo de tela
![Tela de criar conta cliente parte 1](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU02%20-%20p1%20Cadastrar%20conta%20cliente.png)
![Tela de criar conta cliente parte 2](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU02%20-%20p2%20Cadastrar%20conta%20cliente.png)

<br>

## Diagrama de sequencia inicial

![Fluxo acessar catalogo de produtos](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/diagrama-de-sequencia-02-criar-conta-cliente.png)

## Fluxograma de negócio
![Fluxo acessar catalogo de produtos](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/1%20acessar%20catalogo%20de%20produtos.png)

## Fluxograma de negócio
![Fluxo criar conta cliente](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/2%20criar%20conta%20cliente.png)

---
<br>

## Especificação do caso de uso

<br> | CDU02 - Acessar catálogo de produtos
---|---
**Descrição** | O cliente precisa se cadastrar para poder fazer compras na CLKP
**Nível** | Objetivo do cliente
**Ator principal** | Cliente
**Pré-condições** | Cliente precisa ter endereço de email e CPF
**Pós-condições** | Conta foi criada. O cliente tem acesso ao catálogo de produtos e pode fazer compras.

<br>

### Fluxo principal

Ações do **cliente** | Ações do **sistema**
--|--
(1) O cliente acessa o site do sistema na página de criação de conta; | <br>
(2) O cliente insere o nome completo, um email e uma senha; | (3) O sistema verifica se o email é válido e a senha é forte o suficiente ;
<br> | (4) Sistema apresenta tela com mais informações cadastrais;
(5) Cliente insere CPF e informações de endereço; | <br>
(6) Cliente aceitar termos e política do sistema; | <br>
(7) Cliente finaliza criação de conta;  <br> | (8) Sistema verifica se o CPF é válido; <br> 
<br> | (9) Sistema efetua criação de conta do cliente e manda um email de notificação;
<br> | (10) Sistema redireciona cliente para a página de catálogo de produtos.

<br>

### Fluxos alternativos
#### 3a. Cliente insere email inválido: <br>
Ações do cliente | Ações do sistema
--|--
<br> | (1) Sistema exibe mensagem de “email inválido” para cliente e<br> pede que insira um email válido;
(2) Cliente corrige o email. | <br>

<br>

#### 3b. Cliente insere senha fraca (com menos de 8 caracteres e sem letra maiúscula):
Ações do cliente | Ações do sistema
--|--
<br> | (1) Site do sistema exibe mensagem “senha inválida” para cliente<br> e pede ao cliente inserir uma senha mais forte;
(2) Cliente corrige a senha. | <br>

<br>

#### 6a. Cliente não aceitou termos e política do sistema
Ações do cliente | Ações do sistema
--|--
<br> | (1) Sistema exibe mensagem “Para se registrar, você precisa<br> aceitar termos e políticas do sistema”
(2) Cliente aceita termos e política de uso |

<br>

#### 8a. Cliente insere CPF inválido
Ações do cliente | Ações do sistema
--|--
<br> | (1) Sistema exibe mensagem “insira um CPF válido”
(2) Cliente corrige o CPF | 

<br>

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU01---Acessar-cat%C3%A1logo-de-produtos) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU03---Efetuar-compra)

<br><br>