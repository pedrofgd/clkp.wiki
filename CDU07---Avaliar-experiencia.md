# CDU07 - Avaliar experiência (NPS)

**Aluno:** Pedro Figueiredo Dias <br>
**TIA:** 41990455

<br>

## Protótipo de tela

![Tela de avaliar experiência NPS](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU07%20-%20Avaliar%20experi%C3%AAncia.png)

<br>


## Diagrama de sequência inicial

![Diagrama de sequência de Efetuar compra](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/diagrama-sequencia-07-avaliar-experiencia.png)


## Fluxograma de negócio
![Fluxo avaliar experiencia](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/7%20avaliar%20experiencia%20nps.png)

---
<br>

## Especificação do caso de uso

<br> | CDU07 - Avaliar experiência (NPS)
---|---
**Descrição** | Essa é uma medida para avaliar a satisfação dos clientes no uso do sistema.<br> O cliente dá uma nota de 1 a 10 para sua experiência na plataforma.
**Nível** | Objetivo do cliente
**Ator principal** | Cliente
**Pré-condições** | Cliente ter efetuado uma compra
**Pós-condições** | O sistema recebe a opinião do cliente e armazena esse dado relacionado à loja responsável.<br> A loja tem acesso a resposta do cliente.

<br>

### Fluxo principal
Ações do **cliente** | Ações do sistma
--|--
<br> | (1) Sistema envia ao cliente email com um link para responder a pesquisa de avaliação;
(2) Cliente acessa o link; <br> (3) Cliente responde à pesquisa com uma nota de 1 a 10; <br> (4) Cliente opta ou não por escrever um comentário; <br> (5) Cliente responde a pesquisa; | (6) Sistema apresenta uma mensagem de agradecimento ao cliente; <br> (7) Sistema armazena esse dado.


<br>

### Fluxos alternativos
#### 2a. Cliente não abre o email:
Ações do **cliente** | Ações do sistma
--|--
<br> | (1) Sistema aguarda duas semanas e envia um novo email na tentativa de obter a resposta do cliente.


[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU06---Devolver-produto) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU08---Denunciar-loja)

<br><br>

