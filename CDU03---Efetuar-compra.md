# CDU03 - Efetuar compra

**Aluno:** Pedro Figueiredo Dias <br>
**TIA:** 41990455

<br>

## Protótipo de tela
![Tela de produto específico](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU01%20-%20Olhar%20produto%20espec%C3%ADfico.png)
![Tela de efetuar compra](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU03%20-%20Efetuar%20compra.png)

<br>

## Diagrama de sequência inicial
**Passo a passo**:
* 1 - **Cliente adiciona pedidos ao carrinho**
* 2 - **Cliente seleciona opções exigidas para cada produto**
* 3 - **Cliente acessa página do carrinho**
* 4 - Sistema exibe produtos no carrinho
* 5 - **Cliente adiciona forma de pagamento**
* 6 - **Cliente efetua compra**
* 7 - Sistema envia dados para o serviço de pagamento e notifica cliente sobre pagamento efetuado

![Diagrama de sequência de Efetuar compra](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagrama%20de%20sequencia/EfetuarCompra%20inicial.png)

<br>

## Diagrama de sequência completo

![Diagrama de sequência de Efetuar compra](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagrama%20de%20sequencia/03%20Efetuar%20compra.png)

[Link da imagem em PNG, caso facilite para visualizar](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagrama%20de%20sequencia/03%20Efetuar%20compra.png)

### Diagrama de Classes de Projeto

![Diagrama de classes de projeto](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/Diagrama%20de%20classe%20dom%C3%ADnio%20-%20Efetuar%20Compra.png)

[Diagrama de classes de projeto](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/Diagrama%20de%20classe%20dom%C3%ADnio%20-%20Efetuar%20Compra.png)

## Fluxograma de negócio
![Fluxo efetuar compra](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/3%20efetuar%20compra.png)

---
<br>

## Especificação do caso de uso

<br> | CDU03 - Efetuar compra
---|---
**Descrição** | Situação em que o cliente já escolheu os produtos que deseja, já os adicionou <br>ao carrinho e está pronto para informar os dados de pagamento e efetivar a compra.
**Nível** | Objetivo do cliente
**Ator principal** | Cliente
**Pré-condições** | Cliente deve ter adicionado um ou mais produtos ao carrinho. <br>Cliente deve ter conta na plataforma e estar logado.
**Pós-condições** | O sistema processa o pedido e envia para o sistema externo de pagamento.

<br>

### Fluxo principal
Ações do **cliente** | Ações do **sistema** | Ações da loja
--|--|--
(1) O cliente adiciona a quantidade de produtos que deseja ao carrinho | <br> | 
(2) O cliente seleciona as opções exigidas para cada produto no carrinho (cor, quantidade) | <br> |
(3) Cliente acessa a página de carrinho que mostra os produtos adicionados | (4) Sistema preenche endereço de entrega com os dados da conta do cliente |
(5) Cliente seleciona forma de pagamento e fornece os dados necessários | <br> |
(6) Cliente efetua compra | (7) Sistema envia dados de pagamento para serviço de pagamento |
<br> | (8) Sistema atualiza o status do pedido para “Pagamento efetuado” | <br>
<br> | (9) Sistema notifica o cliente por email sobre a atualização no status. | <br>
<br> | <br> | (10) A loja recebe o pedido.

<br>

### Fluxos alternativos

#### 4a. Cliente deseja trocar o endereço
Ações do **cliente** | Ações do **sistema**
--|--
<br> | (1) Sistema apresenta campos para inserir logradouro, número, <br>bairro, cidade, complemento e ponto de referência
(2) Cliente preenche os dados e confirma a alteração de endereço | 
 
#### 5a. Pagamento em boleto
Ações do **cliente** | Ações do **sistema** | Ações do sistema de pagamento
--|--|--
<br> | (1) O sistema solicita o boleto ao serviço de pagamento <br>e disponibiliza para o cliente; |
(2) Cliente efetuar o pagamento; | <br> | (3) Sistema de pagamento aguarda o pagamento ser <br>efetuado (em média 3 dias para o boleto ser debitado);
<br> | (4) Volta para o passo 8 do fluxo principal. |

#### 5b. Pagamento em cartão de crédito
Ações do **cliente** | Ações do **sistema** | Ações do sistema de pagamento
--|--|--
<br> | (1) Sistema pede as informações do cartão (número do cartão, nome do titular,<br>código de segurança e data de validade); |
(2) Cliente seleciona o número de parcelas para o pagamento; | <br> | (3) Sistema de pagamento aguarda o pagamento<br> ser efetuado;
<br> | (4) Volta para o passo 8 do fluxo principal. |

#### 5c. Pagamento em cartão de débito
Ações do **cliente** | Ações do **sistema** | Ações do sistema de pagamento
--|--|--
<br> | (1) Sistema pede as informações do cartão (número do cartão, nome do titular, <br>código de segurança e data de validade); |
(2) Cliente seleciona o número de parcelas para o pagamento; | <br> | (3) Sistema de pagamento aguarda o pagamento<br> ser efetuado;
<br> | (4) Volta para o passo 8 do fluxo principal. |

#### 5d. Cliente insere dados de pagamento inválidos
Ações do **cliente** | Ações do **sistema**
--|--
<br> | (1) Sistema exibe mensagem “dados inválidos” ao cliente e pede ao cliente inserir os dados válidos;
#2) Cliente corrige as informações; | (3) Volta para o passo 6 do fluxo principal.

#### 8a. Pagamento reprovado
Ações do **cliente** | Ações do **sistema**
--|--
<br> | (1) Sistema envia email para o cliente informando que o pagamento não foi aprovado
#2) Cliente acessa o link do email; | (3) Volta para o passo 4 do fluxo principal.

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU02---Criar-conta-cliente) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU04---Acompanhar-pedido)

<br><br>