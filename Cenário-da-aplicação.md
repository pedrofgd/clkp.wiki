# Diagrama de casos de uso
![Diagrama de casos de uso](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/diagrama-de-casos-de-uso.png)

# Atores e lista de atividades

## 🛍️ **Cliente**

> Os usuários da plataforma.

* Acessar catálogo de produtos
* Cadastrar conta
* Adicionar ao carrinho (extensão de Acessar catálogo de produtos)
* Efetuar compra
* Acompanhar pedido
* Cancelar pedido
* Devolver produto
* Avaliar experiência (NPS)
* Denunciar loja

## 🏬 **Loja**

> As lojas que se cadastram para vender seus produtos na CLKP.

* Cadastrar conta (informações diferentes do cliente) (passa por análise)
* Cadastrar produto
* Remover/Bloquear produto
* Aprovar pedido
* Enviar pedido a transportadora
* Atender cliente (suporte)
* Receber devolução / Devolver dinheiro
* Denunciar cliente

## 👩🏻‍💼 Administrador do sistema
> Pessoas que trabalham na CLKP e gerenciam os usuários do sistema

- Remover cliente
- Aprovar criação de conta loja
- Remover loja


# Atores secundários (externos)

## Serviço de pagamento
> Software externo que vai processar os pagamentos e fazer o dinheiro chegar onde precisa

- Processar pagamentos

## Transportadora
> Empresas como Correios que faram o produto chegar da loja até o cliente

- Transportar produtos (enviar e receber devoluções)
