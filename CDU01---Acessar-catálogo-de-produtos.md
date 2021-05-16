# CDU01 - Acessar catálogo de produtos

**Aluno:** Pedro Figueiredo Dias <br>
**TIA:** 41990455

<br>

Cliente pode ver lista de produtos disponíveis, buscar ou ver informações de um produto específico. <br>
Também tem acesso ao menu, onde pode acessar a página "Meus pedidos".

## Protótipo de tela
![Tela de catálogo de produtos parte 1](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU01%20-%20Acessar%20cat%C3%A1logo%20de%20produtos.png)
![Tela de catálogo de produtos parte 2 - menu](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU01%20-%20Menu.png)
![Tela de catálogo de produtos parte 3 - produto específico](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU01%20-%20Olhar%20produto%20espec%C3%ADfico.png)

<br>

## Fluxograma de negócio
![Fluxo acessar catalogo de produtos](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/1-acessar-catalogo-produtos.jpeg)

---
<br>

## Especificação do caso de uso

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

[próximo](#cdu02---criar-conta-cliente)

<br><br>