# CDU19 - Remover loja
#### Aluno: Kevin Yao Ji <br>

#### TIA: 41916492
<br>

## Protótipo de tela
![Tela remover loja](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU19-P1-Removerloja.jpeg)
![Tela remover loja](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/telas/CDU19-P2-Removerloja.jpeg)

---
<br>
## Diagrama de sequencia inicial

**Passo a passo:**
* 1 - **Administrador acessa lojas**
* 2 - Sistema exibe as lojas
* 3 - **Administrador busca loja por CNPJ**
* 4 - Sistema exibe informações da loja
* 5 - **Administrador solicita remoção da loja**
* 6 - Sistema notifica loja removida

![Fluxo acessar catalogo de produtos](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/diagramas/diagrama-sequencia-remover-loja.png)

## Fluxograma de negócio
![Fluxo remover loja](https://github.com/Pedrofiigueiredo/clkp/blob/master/assets/casos/19%20remover%20loja.png)

---
<br>

## Especificação do caso de uso

<br> | CDU19 - Remover loja
---|---
**Descrição** | Caso uma loja se demonstre problemática para a plataforma ela <br>poderá ser excluída pelos administradores.
**Nível** | Objetivo administrador do sistema
**Ator principal** | Administrador do sistema
**Pré-condições** | Cliente denunciou loja. Administrador do sistema aprovou denúncia.
**Pós-condições** | Loja não pode mais vender no sistema pelo CNPJ e nome cadastrado.

<br>

---

### Fluxo principal
Ações do administrdor do sistema | <br>
--|--
(1) Administrador do sistema acessa página de controle do sistema; <br> (2) Administrador do sistema busca loja por CNPJ; <br>(3) Administrador do sistema remove a conta da loja do sistema; |

<br>

### Fluxos alternativos

[anterior](https://github.com/Pedrofiigueiredo/clkp/wiki/CDU18---Aprovar-criacao-da-conta-loja)