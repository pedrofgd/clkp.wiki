# Diagrama de classe de domínio

![Diagrama de classes](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/diagrama-de-classes.png)

## Dicionário

### Classe Cliente

Atributos | Descrição | Utilização no sistema
--|--|--
Nome completo | Nome completo do cliente | Para identificação e tratamento do cliente
Email | Endereço de email | Forma de acesso à conta e contato
CPF | Código de pessoa física | Identificação do cliente e questões legais (nota fiscal...)
Endereço | Endereço residencial | Envio dos pedidos
Senha | Senha cadastrada | Acesso com segurança à conta

### Classe Endereço

Atributos | Descrição
--|--
Logradouro | Rua, avenida...
Número | Identificação da residência
Complemento | Informações específicas, em casa de apto, por exemplo
Bairro | Região da cidade
Cidade | Nome da cidade
Estado | Estado brasileiro
Ponto de referência | Forma de facilitar encontrar o local de entrega


### Classe Loja

Atributos | Descrição | Utilização no sistema
--|--|--
Nome da empresa | Nome legal da loja | Identificação da loja
CNPJ/MEI | Número do cadastro de pessoa jurídica da loja | Identificação da loja e questões legais (nota fiscal...)
Email corporativo | Endereço de email | Acesso à conta e forma de comunicação
Rede social | Perfil de rede social | Utilizado na avaliação da criação da loja
Endereço | Endereço da empresa | Utilizado na avaliação da criação da loja e questões legais
WhatsApp | Número de telefone com WhatsApp | Forma de contato

### Classe Carrinho

Atributos | Descrição
--|--
Produtos | Lista de produtos que o cliente adicionou ao carrinho
Valor Total | Soma do valor de todos os produtos

### Classe Produto

Atributos | Descrição
--|--
Nome do produto | Identificação do produto
Descrição | Características e detalhes do produto 
Fotos | Imagens do produto
Preço | Valor cobrado por uma unidade
Cores | Opções de cor do produto disponíveis
Quantidade em estoque | Número de produtos disponíveis para venda

### Classe Pedido
Atributos | Descrição
--|--

### Classe Pagamento

Atributos | Descrição
--|--
Forma de pagamento | Opção escolhida (cartão de crédito, boleto etc)
CPF | Código de pessoa física 
Endereço | Endereço residencial de entrega
Parcelas | Opção disponível para algumas formas de pagamento para dividir o pagamento em n meses
Status | Condição do pagamento (aprovado, aguardando pagamento, pagamento recusado)