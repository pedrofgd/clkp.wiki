# CDU01 - Acessar catálogo de produtos

**Aluno:** Pedro Figueiredo Dias <br>
**TIA:** 41990455

<br>

Cliente pode ver lista de produtos disponíveis, buscar ou ver informações de um produto específico. <br>
Também tem acesso ao menu, onde pode acessar a página "Meus pedidos".

## Protótipo de tela
![Tela de catálogo de produtos parte 1](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU01%20-%20Acessar%20cat%C3%A1logo%20de%20produtos.png)
![Tela de catálogo de produtos parte 3 - produto específico](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU01%20-%20Olhar%20produto%20espec%C3%ADfico.png)

<br>

## Diagrama de sequencia inicial

**Passo a passo:**
* 1 - **Cliente acessa catalogo de produtos**
* 2 - Sistema exibe os produtos
* 3 - **Cliente adiciona produtos ao carrinho com as especificações do produto exigidas**
* 4 - Sistema direciona cliente para a página de login
* 5 - **Cliente efetua login**

![Fluxo acessar catalogo de produtos](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/diagrama-de-sequencia-01-acessar-catalogo.png)

## Fluxograma de negócio
![Fluxo acessar catalogo de produtos](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/1%20acessar%20catalogo%20de%20produtos.png)

---
<br>

## Especificação do caso de uso
<br> | CDU01 - Acessar catálogo de produtos
---|---
**Descrição** | O cliente entra na página principal do sistema para olhar produtos, pesquisar <br>por itens específicos e adicionar ao carrinho. Qualquer cliente pode acessar o catálogo, <br>mas somente clientes logados podem efetuar compras.
**Nível** | Objetivo do cliente
**Ator principal** | Cliente
**Pré-condições** | -
**Pós-condições** | Cliente pode adicionar produtos ao carrinho

<br>

#### Fluxo principal

Ações do **cliente** | Ações do **sistema**
--|--
(1) Acessa o site do catálogo de produtos | (2) Apresenta para o cliente os produtos disponíveis do catálogo | 
(3) Adiciona produtos ao carrinho | (4) Redireciona cliente para a página de login
(4) Efetua login | (5) Adiciona produto escolhido ao carrinho do cliente

<br>

#### Fluxos alternativos

- Cliente pode adicionar pedido ao carrinho
  - Cliente cria conta ou faz login
- Cliente pode acessar página de “Meus Pedidos” para ver todos os pedidos feitos

<br>

[próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU02---Criar-conta-cliente)

<br><br>