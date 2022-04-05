### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|07/04/2018|   0.1    |  Criação do documento |  Bruno Dantas, Diego Resende, João Vitor e Victor Gomide  |
|07/04/2018|   0.2    |  Adicionando os léxicos |  Bruno Dantas, Diego Resende, João Vitor e Victor Gomide  |
|09/04/2018|   0.3    |  Acrescentando mais léxicos |  Bruno Dantas, João Vitor   |
|10/04/2018|   0.4    |  Melhorando os léxicos, principalmente os impactos |  Bruno Dantas, João Vitor, Paulo Victor, Victor Gomide  |
|10/04/2018|   0.5    | Adicionando atas de reuniões  | Bruno Dantas |
|22/05/2018|   0.6    | Refatoração do documento  | Diego Resende |
|09/06/2018|   1.0    | Adicionando índice e novos léxicos | Paulo Lopes |

#### Pré-Rastreabilidade

* [Ata de Reunião](https://github.com/Requisitos-2018-1-iFood/iFood/blob/master/Atas%20de%20reunioes/Ata%20de%20Reuni%C3%A3o%20-%20Cen%C3%A1rio%20e%20L%C3%A9xico.pdf)
* [Ata de Reunião](https://github.com/Requisitos-2018-1-iFood/iFood/blob/master/Atas%20de%20reunioes/Ata%20de%20Reuni%C3%A3o%20-%20L%C3%A9xico.pdf)

## Léxicos

> "Léxicos responsáveis por esclarecer qualquer dúvida a respeito de termos utilizados nesta wiki durante o projeto IFood."

---

## Índice

* [Adicional](#adicional)<br/>
* [Aplicativo](#aplicativo)<br/>
* [Avaliação](#avaliação)<br/>
* [Busca](#busca)<br/>
* [Cadastro](#cadastro)<br/>
* [Cardápio](#cardápio)<br/>
* [Carrinho](#carrinho)<br/>
* [Categoria](#categoria)<br/>
* [Configurações](#configurações)<br/>
* [Descobrir](#descobrir)<br/>
* [Endereço](#endereço)<br/>
* [Entrega](#entrega)<br/>
* [Entregador](#entregador)<br/>
* [Estrela](#estrela)<br/>
* [Favoritar Restaurante](#favoritar-restaurante)<br/>
* [Formas de Pagamento](#formas-de-pagamento)<br/>
* [Lista de Restaurante](#lista-de-restaurante)<br/>
* [Pagamento](#pagamento)<br/>
* [Pedido](#pedido)<br/>
* [Perfil](#perfil)<br/>
* [Prato](#prato)<br/>
* [Restaurante](#restaurante)<br/>
* [Usuário](#usuário)<br/>
* [Visitante](#visitante)<br/>
* [Voucher](#voucher)<br/>

---

## Adicional
[Voltar ao Índice](#Índice)

| NOME          | Adicional                                                               |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         | Acompanhamento, bebida ou sobremesa oferecido ao [usuário](#usuário) junto ao [prato](#prato) relacionado. |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - Os adicionais são oferecidos pelo [restaurante](#restaurante). <br /> 2 - O [usuário](#usuário) acrescenta adicionais ao [prato](#prato). <br /> 3 - O [adicional](#adicional) pode ser cobrado ou já estar incluso ao valor do [prato](#prato). |
| SINÔNIMO(S)   | Acompanhamento                                                          |

## Aplicativo
[Voltar ao Índice](#Índice)

| NOME          | Aplicativo                                          |
|---------------|------------------------------------------------------|
| NOÇÃO         | Plataforma eletrônica na qual o [usuário](#usuário) / [visitante](#visitante) utiliza para [realizar um pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pedido) do [prato](#prato) que deseja comprar de um determinado [restaurante](#restaurante). |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    |1 - Realiza a tarefa de mediador entre o [restaurante](#restaurante) e o [usuário](#usuário). <br /> 2 - [Usuário](#usuário) acessa o aplicativo para realizar o [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pedido) de seu [prato](#prato).<br />3 - Exibe as informações e [pratos](#prato) dos [restaurantes](#restaurante) cadastrados no [aplicativo](#aplicativo). |
| SINÔNIMO(S)   | plataforma, Ifood |

## Avaliação
[Voltar ao Índice](#Índice)

| NOME          | Avaliação                                                                   |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         | Expressão da opinião pelo [usuário](#usuário) a respeito de um [prato](#prato) e/ou [restaurante](#restaurante) por meio de [estrelas](#estrela) adicionando um possível comentário. |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - O [restaurante](#restaurante) recebe a avaliação do [usuário](#usuário). <br /> 2 - O [aplicativo](#aplicativo) exibe as médias das [avaliações](#avaliação) dos [restaurantes](#restaurante) cadastrados. <br /> 3 - Os [usuários](#usuário) e/ou [visitantes](#visitante) podem visualizar as [avaliações](#avaliação). <br /> 4 - O usuário só poderá avaliar um [prato](#prato) ou [restaurante](#restaurante) caso tenha efetuado um [pedido](#pedido). |
| SINÔNIMO(S)   | Opinião                                                                  |

## Busca
[Voltar ao Índice](#Índice)

| NOME          | Busca                         |
|---------------|------------------------------------------------------|
| NOÇÃO         | Procura feita pelo [usuário](#usuário) e/ou [visitante](#visitante) por um [prato](#prato) e/ou [restaurante](#restaurante) específico. |
| CLASSIFICAÇÃO | Objeto                                               |
| IMPACTO(S)    | 1 - O [usuário](#usuário) e/ou [visitante](#visitante) pode fazer a [busca](#busca) por um [prato](#prato) e/ou [restaurante](#restaurante) específico através de palavras-chave. <br /> 2 - O [usuário](#usuário) e/ou [visitante](#visitante) pode fazer a [busca](#busca) utilizando os [filtros rápidos](link), para maior praticidade. <br /> 3 - O [usuário](#usuário) e/ou [visitante](#visitante) pode fazer a [busca](#busca) utilizando os [filtros personalizados](link), para maior efetividade na escolha do [restaurante](#restaurante) e/ou [prato](#prato) desejado. |
| SINÔNIMO(S)   | Procura, Pesquisa                             |

## Cadastro
[Voltar ao Índice](#Índice)

| NOME          | Cadastro                                           |
|---------------|----------------------------------------------------|
| NOÇÃO         |  Registro das informações do [usuário](#usuário).  |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - Somente o [visitante](#visitante) pode efetuar um [cadastro](#cadastro). <br /> 2 - O [visitante](#visitante) pode [efetuar o cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#cadastrar-se-no-ifood) usando o Facebook.<br /> 3 - O [visitante](#visitante) pode [efetuar o cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#cadastrar-se-no-ifood) adicionando suas informações pessoais direto no [aplicativo](#aplicativo). <br /> 4 - O [visitante](#visitante), após [efetuar o cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#cadastrar-se-no-ifood), torna-se [usuário](#usuário) e passa a ter acesso a mais funcionalidades. |
| SINÔNIMO(S)   | Registro  | 

## Cardápio
[Voltar ao Índice](#Índice)

| NOME          | Cardápio                                                              |
|---------------|-----------------------------------------------------------------------|
| NOÇÃO         | Lista contendo todos os [pratos](#prato) de um [restaurante](#restaurante), divididos em [categorias](#categoria). |
| CLASSIFICAÇÃO | Objeto                                                                |
| IMPACTO(S)    | 1 - O [usuário](#usuário) e/ou [visitante](#visitante) visualiza o [cardápio](#cardápio), bem como a descrição, o valor e a foto dos [pratos](#prato). <br /> 2 - O [usuário](#usuário) e/ou [visitante](#visitante) pode selecionar o [prato](#prato) desejado no [cardápio](#cardápio). <br /> 3 - O [usuário](#usuário) e/ou [visitante](#visitante) pode efetuar a [busca](#busca) por um [prato](#prato) específico no [cardápio](#cardápio). |
| SINÔNIMO(S)   |           |

## Carrinho
[Voltar ao Índice](#Índice)

| NOME          | Carrinho                                                          |
|---------------|-------------------------------------------------------------------|
| NOÇÃO         | Página que reúne os [pratos](#prato) escolhidos pelo [usuário](#usuário), suas respectivas quantidades, [adicionais](#adicional) e valores. |
| CLASSIFICAÇÃO | Objeto                                                            |
| IMPACTO(S)    | 1 - O [usuário](#usuário) [adiciona prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#adicionar-um-prato-ao-carrinho) <br /> 2 - O [usuário](#usuário) retira [prato](#prato) do [carrinho](#carrinho). <br /> 3 - O [usuário](#usuário) pode alterar a quantidade de um [prato](#prato) no carrinho. <br />  4 - O [usuário](#usuário) pode adicionar outros [pratos](#prato) ao carrinho. <br /> 5 - O [usuário](#usuário) visualiza o valor total do [pedido](#pedido), já incluso o valor da taxa de [entrega](#entrega). <br /> 6- O [usuário](#usuário) envia os [pratos](#prato) listados no [carrinho](#carrinho) para a página de [pagamento](#pagamento) |
| SINÔNIMO(S)   |                                                                   |

## Categoria
[Voltar ao Índice](#Índice)

| NOME          | Categoria                                          |
|---------------|------------------------------------------------------|
| NOÇÃO         | Organização dos [pratos](#prato) em temas pré-definidos pelo [restaurantes](#restaurante). |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - [Restaurante](#restaurante) escolhe as [categorias](#categoria) que deseja em seu [cardápio](#cardápio).<br />2 - O [usuário](#usuário) escolhe uma das [categorias](#categoria) para selecionar seu [prato](#prato). |
| SINÔNIMO(S)   |  Tipos |

## Configurações
[Voltar ao Índice](#Índice)

| NOME          | Configurações                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | [Usuário](#usuário) pode alterar os dados pessoais e gerais do [aplicativo](#aplicativo). |
| CLASSIFICAÇÃO | Objeto                                              |
| IMPACTO(S)    | 2 - O [usuário](#usuário) acessa as configurações na aba de perfil. <br /> 2 - O [usuário](#usuário) pode editar seus dados pessoais. <br /> 3 - O [usuário](#usuário) pode visualizar e alterar os [endereços](#endereço) anteriormente cadastrados. <br /> 4 -  O [usuário](#usuário) pode verificar se as suas [avaliações](#avaliação) realizadas anteriormente estão pendentes ou se já foram averiguadas pelo [aplicativo](#aplicativo).<br /> 5 -O [usuário](#usuário) pode sair do [aplicativo](#aplicativo) .<br /> 6 -O [usuário](#usuário) pode sugerir [restaurantes](#restaurante) não cadastrados no [aplicativo](#aplicativo) .<br />7 -O [usuário](#usuário) pode alterar as notificações que deseja receber.<br />8 -O [usuário](#usuário) pode limpar o histórico de [busca](#busca).<br />8 -O [usuário](#usuário) pode acessar as informações de contato da equipe do [Ifood](#aplicativo).<br />10 -O [usuário](#usuário) tem acesso ao termo de uso do [aplicativo](#aplicativo). |
| SINÔNIMO(S)   |                                  |

## Descobrir
[Voltar ao Índice](#Índice)

| NOME          | Descobrir                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         |  Organização já pré-definidas sugeridas pelo [aplicativo](#aplicativo) dos [pratos](#prato) e/ou [restaurantes](#restaurante). |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - O [usuário](#usuário) acessa a aba descobrir<br /> 2 - O [usuário](#usuário) visualiza os [pratos](#prato) e/ou [restaurantes](#restaurante) sugeridos pelo [aplicativo](#aplicativo).<br />3 - O [usuário](#usuário) pode fazer um [pedido](#pedido) dos [pratos](#prato) sugeridos .<br />  4 - Os [pratos](#prato) e [restaurantes](#restaurante) sugeridos pelo [aplicativo](#aplicativo) são organizados por temas pré-definidos.<br />|
| SINÔNIMO(S)   |                     | 

## Endereço
[Voltar ao Índice](#Índice)

| NOME          | Endereço                                     |
|---------------|------------------------------------------------------|
| NOÇÃO         | [Usuário](#usuário) registra o local de onde a [entrega](#entrega) será efetuada.  |
| CLASSIFICAÇÃO | Objeto                                      |
| IMPACTO(S)    | 1 - O [pedido](#pedido) será entregue no local do endereço indicado pelo [Usuário](#usuário).<br /> 2 - O [endereço](#endereço) poderá ser alterado antes da efetivação do [pedido](#pedido).<br /> 3 - O [usuário](#usuário) pode cadastrar o [endereço](#endereço) automaticamente usando o gps do smartphone.<br /> 4 - O [usuário](#usuário) pode cadastrar o [endereço](#endereço) através do CEP.<br /> 5 - O [usuário](#usuário) pode complementar o [endereço](#endereço) já cadastrado.<br /> 6 - O usuário pode selecionar o [endereço](#endereço) já utilizado anteriormente, acessando o histórico de [endereço](#endereço). |
| SINÔNIMO(S)   | localização |

## Entrega
[Voltar ao Índice](#Índice)

| NOME          | Entrega                                    |
|---------------|------------------------------------------------------|
| NOÇÃO         | O [restaurante](#restaurante) envia o [pedido](#pedido) solicitado ao cliente atraves do [entregador](#entregador), e ele deverá levar até o [endereço](#endereço) especificado pelo [usuário](#usuário). |
| CLASSIFICAÇÃO | Objeto                                      |
| IMPACTO(S)    | 1 - [Usuário](#usuário) recebe o [pedido](#pedido).<br /> 2 - O [restaurante](#restaurante) recebe a solicitação do [pedido](#pedido) feito pelo [usuário](#usuáio).<br /> 3 - O [entregador](#entregador) recebe o [pedido](#pedido) feito pelo [restaurante](#restaurante), para que seja entregue ao [usuário](#usuário). |
| SINÔNIMO(S)   |                                |

## Entregador
[Voltar ao Índice](#Índice)

| NOME          | Entregador                                    |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que realiza a [entrega](#entrega) do pedido. |
| CLASSIFICAÇÃO | Sujeito                                      |
| IMPACTO(S)    | 1 - O [entregador](#entregador) recebe o [pedido](#pedido) do [restaurante](#restaurante). <br /> 2 - O [entregador](#entregador) recebe o [pagamento](#pagamento) do [usuário](#usuário), caso o [usuário](#usuário) opte pelo [pagamento](#pagamento) no ato da [entrega](#entrega). <br /> 3 - O [entregador](#entregador) encaminha o [pedido](#pedido) para o [endereço](#endereço) fornecido pelo [usuário](#usuário) que o realizou. <br /> 4 - O [entregador](#entregador) [entrega](#entrega) o [pagamento](#pagamento) recebido pelo [usuário](#usuário) ao [restaurante](#restaurante), caso seja dinheiro em espécie. | 
| SINÔNIMO(S)   |                       |

## Estrela
[Voltar ao Índice](#Índice)

| NOME          | Estrela                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | Ícone ao qual o [usuário](#usuário) usa para avaliar um [restaurante](#restaurante). |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    |1 - A [avaliação](#avaliação) das [estrelas](#estrela) variam de 1 a 5.<br /> 2 - [Usuário](#usuário) pode avaliar um [prato](#prato) ou [restaurante](#restaurante) utilizando [estrelas](#estrela).<br/>3 -O [restaurante](#restaurante) exibe a média das [estrelas](#estrela) avaliadas pelos [usuários](#usuário). |
| SINÔNIMO(S)   |   |

## Favoritar Restaurante
[Voltar ao Índice](#Índice)

| NOME          | Favoritar Restaurante                                          |
|---------------|------------------------------------------------------|
| NOÇÃO         | [Usuário](#usuário) ao escolher um [restaurante](#restaurante) pode salvá-lo em seus favoritos. |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - O [restaurante](#restaurante) favoritado é salvo no [perfil](#perfil) do [usuário](#usuário).<br />2 - O [usuário](#usuário) pode visualizar os [restaurantes](#restaurante) salvos no seu [perfil](#perfil) de [usuário](#usuário).<br />3 - O [usuário](#usuário) pode escolher um dos [restaurantes](#restaurante) favoritados para fazer o seu [pedido](#pedido). |
| SINÔNIMO(S)   |                                        |

## Formas de pagamento
[Voltar ao Índice](#Índice)

| NOME          | Formas de pagamento                                  |
|---------------|------------------------------------------------------|
| NOÇÃO         | Meio ao qual o [usuário](#usuário) escolhe uma das opções de [pagamento](#pagamento) dentro do [aplicativo](#aplicativo). |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - [Usuário](#usuário) após escolher o [prato](#prato) desejado seleciona "escolher forma de pagamento".<br /> 2 - [Usuário](#usuário) pode pagar utilizando o cartão de crédito/débito.<br />3 - [Usuário](#usuário) pode pagar utilizando tickets/vale refeição.<br />4 - [Usuário](#usuário) pode pagar utilizando dinheiro em espécie, no ato do recebimento do [pedido](#pedido) feito pelo [entregador](#entregador).<br />5 - [Usuário](#usuário) pode utilizar o voucher(cupom de desconto), que concede desconto no valor total do [pedido](#pedido). |
| SINÔNIMO(S)  | | 

## Lista de Restaurante
[Voltar ao Índice](#Índice)

| NOME          | Lista de Restaurantes                         |
|---------------|------------------------------------------------------|
| NOÇÃO         | O [aplicativo](#aplicativo) exibe todos os [restaurantes](#restaurante) cadastrados da região do [usuário](#usuário). |
| CLASSIFICAÇÃO | Objeto                                               |
| IMPACTO(S)    | 1 - O [aplicativo](#aplicativo) exibe ao iniciar a lista dos restaurantes [cadastrados](#cadastro) da região. <br />2 - O [Usuário](#usuário) e/ou [Visitante](#visitante) pode escolher um dos [restaurantes](#restaurante) cadastrados para realização do [pedido](#pedido). <br />3 - O [usuário](#usuário) / [visitante](#visitante) pode visualizar a média das [avaliações](#avaliação), a distância entre o [endereço](#endereço) do [usuário](#usuário) e o [restaurante](#restaurante), e a média do tempo de [entrega](#entrega) do [restaurante](#restaurante). |
| SINÔNIMO(S)   |                                              |

## Pagamento
[Voltar ao Índice](#Índice)

| NOME          | Pagamento                                        |
|---------------|------------------------------------------------------|
| NOÇÃO         | Retribuição de um serviço prestado ao [Usuário](#usuário) pelo [aplicativo](#aplicativo). |
| CLASSIFICAÇÃO | Objeto                                            |
| IMPACTO(S)    | 1- O usuário pode optar fazer o [pagamento](#pagamento) pelo [aplicativo](#aplicativo) ou pelo [entregador](#entregador).<br />2 - O [Usuário](#usuário) após escolher a [forma de pagamento](#formas-de-pagamento) aguarda a [entrega](#entrega) do [pedido](#pedido).<br />3 - O [Usuário](#usuário) que opte a [forma de pagamento](#formas-de-pagamento) pelo [aplicativo](#aplicativo), apenas aguarda a [entrega](#entrega) realizada pelo [entregador](#entregador).<br />4 - O [Usuário](#usuário) que opte a [forma de pagamento](#formas-de-pagamento) no dinheiro em espécie, aguarda a [entrega](#entrega) para que assim o pagamento seja efetivado direto com o [entregador](#entregador). <br/>5 - [Usuário[(#usuario) insere o [voucher](#voucher) para obter vantagens ao [realizar pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pagamento). |
| SINÔNIMO(S)  | [Realizar pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pagamento). |  

## Pedido
[Voltar ao Índice](#Índice)

| NOME          | Pedido                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | Engloba a escolha do [restaurante](#restaurante) e a do [prato](#prato) até o [pagamento](#pagamento) realizado pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).   |
| CLASSIFICAÇÃO | Objeto                                             |
| IMPACTO(S)    | 1 - O [Usuário](#usuário) escolhe o [restaurante](#restaurante) desejado. <br /> 2 - O [Usuário](#usuário) escolhe o [prato](#prato) desejado. <br /> 3 - O [Usuário](#usuário) envia o [prato](#prato) para o [carrinho](#carrinho). <br /> 4 - O [Usuário](#usuário) escolhe a [forma de pagamento](#formas-de-pagamento). <br /> 5 - O [Usuário](#usuário) aguarda a [entrega](#entrega) do [pedido](#pedido) realizado pelo [entregador](#entregador). |
| SINÔNIMO(S)   |                                     | 

## Perfil
[Voltar ao Índice](#Índice)

| NOME          | Perfil                                           |
|---------------|------------------------------------------------------|
| NOÇÃO         | [Usuário](#usuário) pode visualizar todos os [restaurantes favoritados](#favoritar-restaurante) e alterar as [configurações](#configurações) do [aplicativo](#aplicativo) e pessoais.  |
| CLASSIFICAÇÃO | Objeto                                              |
| IMPACTO(S)    | 1 - O [usuário](#usuário) e/ou [visitante](#visitante) acessa a aba "Eu" para visualizar as informações do perfil. <br />1 - Visualizar os [restaurantes favoritados](#favoritar-restaurante). <br /> 1 - Acessar qualquer [restaurantes favoritados](#favoritar-restaurante). <br /> 3 - Acessar as [configurações](#configurações) do [aplicativo](#aplicativo) e pessoais. |
| SINÔNIMO(S)   |                                  |

## Prato
[Voltar ao Índice](#Índice)

| NOME          | Prato                                                               |
|---------------|-------------------------------------------------------------------------|
| NOÇÃO         | Refeições oferecidas por um [restaurante](#restaurante) listadas em seu [cardápio](#cardápio). |
| CLASSIFICAÇÃO | Objeto                                                                  |
| IMPACTO(S)    | 1 - [Usuário](#usuário) [adiciona prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#adicionar-um-prato-ao-carrinho). <br /> 2 -Os [pratos](#prato) são organizados em [categorias](#categoria). <br /> 2 - Os [pratos](#prato) têm descrições que podem ser visualizadas pelo [usuário](#usuário) e [visitante](#visitante). <br />3 - Os [pratos](#prato) possuem preços. <br /> |
| SINÔNIMO(S)   | Refeição                                                                  |

## Restaurante
[Voltar ao Índice](#Índice)

| NOME          | Restaurantes                         |
|---------------|-------------------------------------------|
| NOÇÃO         | São empresas que estão cadastrados no [aplicativo](#aplicativo) e que oferecem serviços alimentícios e delivery. |
| CLASSIFICAÇÃO | Sujeito                                               |
| IMPACTO(S)    | 1 - O [restaurante](#restaurante) é exibido dentro na [lista de restaurantes](#lista-de-restaurante).<br />2 - O [restaurante](#restaurante) exibe a sua média de [avaliação](#avaliação), o tempo médio de [entrega](#entrega) e a distância entre ele e o [usuário](#usuário). <br />  3 - O [usuário](#usuário) pode realizar a [avaliação](#avaliação) do [restaurante](#restaurante). <br /> 4 - O [restaurante](#restaurante) exibe as informações dos horários de funcionamento e as [formas de pagamento](#formas-de-pagamento). |
| SINÔNIMO(S)   |      estabelecimento, empresa                     |

## Usuário
[Voltar ao Índice](#Índice)

| NOME          | Usuário                                              |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que utiliza as funcionalidades e está cadastrado no sistema.    |
| CLASSIFICAÇÃO | Sujeito                                              |
| IMPACTO(S)    | 1 - [Usuário](#usuário) pode realizar um [pedido](#pedido) <br /> 2 - [Usuário](#usuário) realiza a [avaliação](#avaliação) do [restaurante](#restaurante) e/ou [prato](#prato).<br /> 3 - O [Usuário](#usuário) pode  visualizar o histórico de [pedido](#pedido) <br/> 4 - O [Usuário](#usuário) pode  [favoritar os restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cenário#favoritar-restaurante) e visualizamos em seu [perfil](#perfil). <br /> 5 - O [Usuário](#usuário) pode editar as suas [configurações](#configurações) pessoais.<br />6 - O [Usuário](#usuário) pode fazer tudo que o [visitante](#visitante) faz. |
| SINÔNIMO(S)   |         cliente                                             |

## Visitante
[Voltar ao Índice](#Índice)

| NOME          | Visitante                                            |
|---------------|------------------------------------------------------|
| NOÇÃO         | Pessoa que não possui [cadastro](#cadastro) no [aplicativo](#aplicativo). |
| CLASSIFICAÇÃO | Sujeito                                              |
| IMPACTO(S)    | 1 - [Visitante](#visitante) [cadastra-se no iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#cadastrar-se-no-ifood) <br /> 2 - O [visitante](#visitante) pode registrar um [endereço](#endereço) / local<br />3 - O [visitante](#visitante) pode visualizar uma [lista de restaurantes](#lista-de-restaurante).<br />4 - O [visitante](#visitante) efetuar uma [busca](#busca) por [prato](#prato) e/ou [restaurante](#restaurante).<br />5 - O [visitante](#visitante) pode selecionar um [restaurante](#restaurante).<br />6 - O [visitante](#visitante) pode selecionar um [prato](#prato).<br />7 - O [visitante](#visitante) pode acrescentar adicionais ao [prato](#prato).<br />8 - [Visitante](#visitante) [adiciona prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#adicionar-um-prato-ao-carrinho) <br />9 - O [visitante](#visitante) pode acessar o [descobrir](#descobrir). |
| SINÔNIMO(S)   |      |

## Voucher
[Voltar ao Índice](#Índice)

|NOME           | VOUCHER |
|---------------|---------|
| NOÇÃO         | Código que permite ao [usuário](#usuário) pagar um valor menor ao [realizar pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pagamento). |
| CLASSIFICAÇÃO | Objeto  |
| IMPACTO(S)    | 1 - [Usuário](#usuário) paga menos nos [pratos](#pratos) selecionados ao [realizar pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pagamento). <br/>2 - O [usuário](#usuário) fica isento do [pagamento](#pagamento) do frete. |
| SINÔNIMO(S)   | Desconto |
