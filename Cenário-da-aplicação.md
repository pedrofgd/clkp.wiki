# Entendendo o cenário de negócio da aplicação

Essa página configura a primeira parte da **Entrega 1**

## Atores e lista de atividades

### 🛍️ **Cliente**

> Os usuários da plataforma.

  - Criar conta na plataforma com informações pessoais
  - Pesquisar produto que almeja
  - Comparar preços entre vendedores
  - Escolher produto e realizar o pagamento
  - Perguntar informações adicionais sobre o pedido caso precise

### 🏬 **Vendedor**

> As lojas que se cadastram para vender seus produtos na CLKP.

  - Se cadastrar no sistema para se tornar vendedor
  - Cadastrar produtos na vitrine da plataforma
  - Definir estoque e quantidades sobre cada produto
  - Avaliar o pedido e caso esteja normal prosseguir com a entrega do pedido
  - Embalar o pedido e enviar para a transportadora
  - Realizar pós e pré atendimento

### 🚙 **Entregador**

> Correios, FedEx... Serviços externos para fazer o produto chegar até o cliente

  - Receber entrega do cliente (vendedor)
  - Cadastrar um código de rastreio ao produto e comprovar entrega
  - Enviar o produto ao centro de logística da empresa
  - Enviar o produto ao cliente final

## Fluxo das atividades

Das várias formas possíveis de organizar o fluxo de atividades do negócio, escolhemos a **BPMN** (_Business Process Model and Notation_), para deixar bem claro qual o percurso de cada ator dentro da aplicação. Usamos o [Whimsical](https://whimsical.com/a) para construir o diagrama simultaneamente.

<img src="https://github.com/Pedrofiigueiredo/CLKP-developers/blob/main/assets/BPMN.jpeg" />
