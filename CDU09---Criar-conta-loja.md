# CDU9 - Criar conta loja

**Aluno:** Pedro Figueiredo Dias <br>
**TIA:** 41990455

<br>

## Protótipo de tela

![Tela de criar conta loja parte 1](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU09%20-%20p1%20Criar%20conta%20loja.png)
![Tela de criar conta loja parte 2](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU09%20-%20p2%20Criar%20conta%20loja.png)

<br>

## Fluxograma de negócio
![Fluxo criar conta loja](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/9%20criar%20conta%20loja.png)

---
<br>

## Especificação do caso de uso

<br> | CDU9 - Criar conta loja
---|---
**Descrição** | Para uma loja poder cadastrar seus produtos e vender na CLKP ela deve ter um cadastro aprovado.<br> Nessa etapa, também, a loja escolhe o plano de pagamento para o uso da plataforma.
**Nível** | Objetivo loja
**Ator principal** | Loja
**Pré-condições** | Loja deve possuir CNPJ/MEI e endereço de email.
**Pós-condições** | Conta loja criada. A Loja poderá adicionar produtos no catálogo.

<br>

---

### Fluxo principal
Ações da loja | Ações do sistema | Ações do administrador do sistema
--|--|--
(1) Loja acessa a página de criar conta lojista; <br> (2) Loja preenche formulário com informações cadastrais; <br> (4) Loja seleciona plano de cobrança; <br> (5) Loja aceita termos e política de uso do sistema; <br> (6) Loja finaliza cadastro e solicita ser aceita no sistema; <br> | (7) Administrador do sistema analisa solicitação da loja; | (3) Sistema apresenta planos disponíveis de associação; <br> (8) Sistema envia email para a loja informando que sua solicitação foi aprovada.

<br>

### Fluxos alternativos
#### 2a. Email inválido


#### 2b. CNPJ inválido


#### 7. Administrador do sistema não aprova solicitação da loja


[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU08---Denunciar-loja) | [próximo](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU10---Cadastrar-produto)
