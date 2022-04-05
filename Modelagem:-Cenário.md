### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|07/04/2018|   0.1    |  Criação do documento |  Bruno Dantas, Diego Resende, João Vitor e Victor Gomide  |
|08/04/2018|   0.2    |  Adição de mais cenários |  Bruno Dantas, Diego Resende, João Vitor e Victor Gomide |
|09/04/2018|   0.2.1    |  Adição de mais cenários |  Martha Dantas                                       |
|09/04/2018|   0.2.2    |  Adição de mais links com léxico |  João Vitor                                  |
|09/04/2018|   0.3      |  Adição de sub cenários |  João Vitor                                           |
|10/04/2018|   0.3.1    |  Adição de cenário e Sub Cenários | Martha Dantas                               |
|10/04/2018|   0.4    |  Adição de links com léxico e ata de reunião | Bruno Dantas, João Vitor           |  
|12/04/2018|   0.5    |  Adição de novos cenários | João Vitor           |  
|17/04/2018|   0.5.1    |  Adição de novos cenários | Bruno Dantas |
|17/04/2018|   0.5.2    |  Adição de novos cenários | João Vitor |
|17/04/2018|   0.6    |  Correção de alguns cenários | Victor Gomide, Martha Dantas |
|05/06/2018|   0.6.1    |  Adiciona novos cenários     | João Vitor, Diego Resende        |
|10/06/2018|   1.0    |  Adição dos índices | Paulo Lopes |
|10/06/2018|   1.1    |  Adição de cenários e corrigindo restrições e exceções | Martha Dantas |

#### Pré-Rastreabilidade

* [Ata de Reunião](https://github.com/Requisitos-2018-1-iFood/iFood/blob/master/Atas%20de%20reunioes/Ata%20de%20Reuni%C3%A3o%20-%20Cen%C3%A1rio%20e%20L%C3%A9xico.pdf)

---

## Índice

* [Acessar o aplicativo do iFood](#acessar-o-aplicativo-do-ifood)<br/>
* [Acessar o Descobrir](#acessar-o-descobrir)<br/>
* [Acessar o menu de configurações](#acessar-o-menu-de-configurações)<br/>
* [Acessar Termos e Condições do iFood](#acessar-termos-e-condições-do-ifood)<br/>
* [Adicionar um prato ao carrinho](#adicionar-um-prato-ao-carrinho)<br/>
* [Adicionar um restaurante aos favoritos](#adicionar-um-restaurante-aos-favoritos)<br/>
* [Buscar restaurante](#buscar-restaurante)<br/>
* [Cadastrar-se no iFood](#cadastrar-se-no-ifood)<br/>
* [Configurar outras notificações](#configurar-outras-notificações)<br/>
* [Definir localização](#definir-localização)<br/>
* [Deslogar do aplicativo](#deslogar-do-aplicativo)<br/>
* [Entrar com o Facebook](#entrar-com-o-facebook)<br/>
* [Entrar com Número do Celular](#entrar-com-número-do-celular)<br/>
* [Entrar em Contato com o iFood](#entrar-em-contato-com-o-ifood)<br/>
* [Entrar Usando Email](#entrar-usando-email)<br/>
* [Fazer login](#fazer-login)<br/>
* [Filtros de Busca](#filtros-de-busca)<br/>
* [Histórico de pedidos](#histórico-de-pedidos)<br/>
* [Limpar histórico de busca](#limpar-histórico-de-busca)<br/>
* [Perfil](#perfil)<br/>
* [Realizar pagamento](#realizar-pagamento)<br/>
* [Realizar Pedido](#realizar-pedido)<br/>
* [Recomendar restaurante](#recomendar-restaurante)<br/>
* [Sugerir restaurante](#sugerir-restaurantes)<br/>
* [Status do pedido](#status-do-pedido)<br/>
* [Visualizar avaliações de um restaurante](#visualizar-avaliações-de-um-restaurante)<br/>
* [Visualizar Cardápio](#visualizar-cardápio)<br/>
* [Visualizar lista de restaurantes](#visualizar-lista-de-restaurantes)<br/>
* [Visualizar resumo do pedido no pagamento.](#visualizar-resumo-do-pedido-no-pagamento)<br/>
* [Visualizar perfil de um restaurante](#visualizar-perfil-de-um-restaurante)<br/>

## Cenários Gerais

###### Acessar o Aplicativo do Ifood
[Voltar ao índice](#Índice)

| Título    	| Acessar o aplicativo do Ifood |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar a [plataforma](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) mobile de forma eficiente |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> Pós condição 1 - Acesso com sucesso <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) inicia seu aparelho <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) inicia o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) com  sucesso no aparelho <br/> |
| Restrição | 1 - Ter o [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) cadastrado no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) |
| Exceção | 1 - Falta de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) <br/> 2 - Problema no servidor pelo [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo)<br/> 3 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) não possui a localização do celular ativada nem possui [endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) cadastrado <br/> |
<br/>

###### Acessar o Descobrir
[Voltar ao índice](#Índice)

| Título    	| Acessar o Descobrir |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar a aba de [descobrir](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#descobrir) para visualizar as [categorias](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#categoria) em que os [pratos](#Pratos) estão organizados |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Acessar o aplicativo <br/> Pós-condição 1 - O [usuário](#usuário) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) visualizar as [categorias](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#categoria) com os [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) da região <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet <br/> 2 - Acesso à [localização](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#endere%C3%A7o) do aparelho <br/> |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) acessa a aba [descobrir](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#descobrir) do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona a [categoria](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#categoria) desejada <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [realiza o pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pedido) <br/> |
| Restrição | --- |
| Exceção | --- |
<br/>

###### Acessar o menu de configurações
[Voltar ao índice](#Índice)

| Título    	| Acessar o menu de configurações |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Acessar o menu de configurações do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Acessar o aplicativo <br/> Pós condição 1 - Acesso ao menu de configurações com sucesso <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [acessa o aplicativo do iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#acessar-o-aplicativo-do-ifood)<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) clica no ícone "Eu" <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "[configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#configura%C3%A7%C3%B5es)", que possui a forma de uma engrenagem. <br/> Menu de [configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#configura%C3%A7%C3%B5es) é acessado com sucesso|
| Restrição | --- |
| Exceção | --- |
<br/>

###### Acessar Termos e Condições do iFood
[Voltar ao índice](#Índice)

| Título    	| Acessar Termos e Condições do iFood |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar os termos e condições disponibilizados pelo iFood |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> Pós condição 1 - Acesso as informações <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) acessa as configurações do aplicativo <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona os termos de uso <br/> |
| Restrição | ---- |
| Exceção | ---- |
<br/>

###### Adicionar um prato ao carrinho
[Voltar ao índice](#Índice)

| Título    	| Adicionar um prato ao carrinho |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Adicionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho) de compras na [plataforma](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) do [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
| Contexto  	| Local - Qualquer local <br/> Tempo - Horário em que o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) que se  deseja adicionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) de seu [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio) esteja aberto <br/> Pré condição 1 - Acessar o aplicativo </>Pós condição - [Prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) adicionado ao [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho) |
| Atores    	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
| Recursos  	| 1 - Acesso à internet. <br/> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular <br/> |
| Episódios 	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [busca um restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#buscar-restaurante) / [visualiza perfil de um restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#visualizar-perfil-de-um-restaurante) que deseja adicionar um [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho). <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona o [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) e os [adicionais](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#adicional) a serem incluídos ao [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho). <br/>[Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) clica no botão "Adicionar ao [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho)".<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) tem o [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) selecionado adicionado ao [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho).|
| Restrição 	| --- |
| Exceção   	| --- |
<br/>

###### Adicionar um restaurante aos favoritos
[Voltar ao índice](#Índice)

| Título    	| Adicionar um restaurante aos favoritos |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Adicionar um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) à lista de favoritos na [plataforma](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) do [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
| Contexto  	| Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 1 - Acessar o aplicativo. <br/> Pré condição 2 - Estar cadastrado no [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). <br/> Pré condição 3 - Estar logado no [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). <br/> Pós condição - [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) adicionado à lista de favoritos |
| Atores    	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos  	| 1 - Acesso à internet. <br/> 2 - [Cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) validado no [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
| Episódios 	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) do [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) e acessa a página do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) que deseja favoritar. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Favoritar à [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)", que possui a forma de um coração. <br/> [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) é adicionado à sua lista de favoritos. |
| Restrição 	| 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não logado <br/> 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) sem conta validada |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou do [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
<br/>

###### Buscar restaurante
[Voltar ao índice](#Índice)

| Título    	| Buscar restaurante |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Encontrar com mais rapidez e precisão um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) ou [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) específico |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Acessar o aplicativo <br/> Pós condição 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) recebe os resultados referentes à sua [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca)<br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
| Recursos | 1 - Acesso à internet |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) acessa o campo de pesquisa <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) insere palavras-chave de sua pesquisa <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona um dos resultados <br/> |
| Restrição | 1 - Haver filtros para maior praticidade e precisão nas buscas do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). |
| Exceção | --- |
<br/>

###### Cadastrar-se no iFood
[Voltar ao índice](#Índice)

| Título    	| Cadastrar-se no ifood |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Realizar [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) no [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) |
|  Contexto   | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré condição 1 - Acessar o aplicativo |
|  Atores     | [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
|  Recursos   | 1 - Acesso à internet |
|  Episódios | [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) clica no botão "Entrar ou cadastrar" <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona a opção "Entrar com o Facebook" <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona a opção "Entrar com número do celular" <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) cadastra-se usando e-mail |
|  Restrição  | 1 - O aplicativo oferece mais de uma opção de cadastro ao usuário. |
|  Exceção    | --- |
<br/>

###### Configurar outras notificações
[Voltar ao índice](#Índice)

| Título    	| Configurar outras notificações |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Configurar outras notificações do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo)|
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> <br/> Pós condição 1 - Outras notificações são ativadas ou desativadas<br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)|
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) [acessa menu de configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#acessar-o-menu-de-configura%C3%A7%C3%B5es) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona a aba "Outras notificações" <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ativa ou desativa as notificações de novidades <br/> Outras notificações são ativadas ou desativadas com sucesso|
| Restrição | --- |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
<br/>

###### Definir localização
[Voltar ao índice](#Índice)

| Título    	| Definir localização |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Definir localização do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo)|
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> <br/> Pós condição 1 - localização é definida<br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) clica "entregar em"<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) clica em adicionar endereço <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) insere seu CEP <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) insere o número de sua casa <br/> Localização é definida|
| Restrição | --- |
| Exceção | 1 - Problema de conexão com a internet pelo [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
<br/>

###### Deslogar do aplicativo do iFood
[Voltar ao índice](#Índice)

| Título    	| Deslogar do aplicativo do iFood |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Realizar logout do [aplicativo do iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo)|
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Acessar o aplicativo <br/> Pré condição 2 - Estar cadastrado no [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). <br/> Pré condição 3 - Estar logado no [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). <br/> Pós condição 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) sai da sua conta no [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo)<br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)|
| Recursos | 1 - Acesso à Internet <br> |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa a página de configurações <br /> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Sair" <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) realiza logout de sua conta com sucesso |
| Restrição | --- |
| Exceção | --- |
<br/>

###### Entrar com o Facebook
[Voltar ao índice](#Índice)

| Título      | Entrar com o Facebook |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Realizar login, com o Facebook, no [IFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
|  Contexto   | Local - Qualquer local. <br/> Tempo - A qualquer horário. <br/> Pré condição 1 - Possuir conta no Facebook.|
|  Atores     |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). |
|  Recursos   | 1 - Acesso à internet. |
|  Episódios  |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Entrar com o facebook". <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para o Facebook. <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) realiza login no Facebook. <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) permite o Ifood a utilizar suas informações do Facebook. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para o seu [perfil](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#perfil). 
|  Restrição  | --- |
|  Exceção    | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) sem conta existente no Facebook. |
<br/>

###### Entrar com Número do Celular
[Voltar ao índice](#Índice)

| Título      | Entrar com Número do Celular |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Realizar login, com o número do celular, no [IFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
|  Contexto   | Local - Qualquer local. <br/> Tempo - A qualquer horário. <br/> Pré condição 1 - Possuir número de telefone celular. |
|  Atores     |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). |
|  Recursos   | 1 - Acesso à internet.|
|  Episódios  |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Entrar com o Número do Celular". <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular. <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) recebe uma sms no número de celular informado com um código de login. <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para uma aba no [Ifood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) para inserir o código recebido. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado confirmação de email cadastrado.<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para o seu [perfil](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#perfil).
|  Restrição  | --- |
|  Exceção    | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) sem número de telefone celular existente. |
<br/>

###### Entrar em Contato com o iFood
[Voltar ao índice](#Índice)

| Título      | Entrar em Contato com o iFood |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Acessar as informações para o contato com o iFood |
|  Contexto   | Local - Qualquer local. <br/> Tempo - A qualquer horário.  <br/> Pré condição 1 - Possuir endereço de e-mail. <br/> Pré condição 2 - Possuir número de telefone. |
|  Atores     |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
|  Recursos   | 1 - Acesso à internet.|
|  Episódios  |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) acessa as configurações. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona a opção de "Fale conosco". <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) escolhe se precisa de ajuda para o cliente ou ao restaurante. <br/> O aplicativo mostra dúvidas e respostas já definidas. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona a opção de enviar uma nova solicitação. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) insere seus dados para enviar a nova solicitação ao aplicativo. <br/> |  
|  Restrição  | 1 - Possuir dados pessoais exigidos pelo aplicativo |
|  Exceção    | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) não preenche os campos exigidos. |
<br/>

###### Entrar Usando Email
[Voltar ao índice](#Índice)

| Título      | Entrar Usando Email |
| ----------- | ----------------------------------------------------------------------------- |
|  Objetivo   | Realizar login, usando email, no [IFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
|  Contexto   | Local - Qualquer local. <br/> Tempo - A qualquer horário.  <br/> Pré condição 1 - Possuir endereço de e-mail. |
|  Atores     |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio). |
|  Recursos   | 1 - Acesso à internet.|
|  Episódios  |  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Entrar Usando Email". <br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para uma aba onde insere o seu email e senha. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é redirecionado para o seu [perfil](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#perfil).
|  Restrição  | --- |
|  Exceção    | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) sem endereço de e-mail existente. |
<br/>

###### Fazer login
[Voltar ao índice](#Índice)

| Título    	| Fazer login |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo  	| Entrar no perfil de usuário para utilizar as funcionalidades exclusivas para usuários. |
| Contexto  	| Local - Qualquer local. <br/> Tempo - A qualquer horário.  <br/> Pré-condição 1 - Ter o aplicativo Ifood instalado. <br/> Pré-condição 2 - Estar cadastrado no Ifood. <br/> Pos-condição 1 - Perfil de usuário ser mostrado na tela.|
| Atores    	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos  	| 1 - Acesso à internet.  |
| Episódios 	| [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa o aplicativo do Ifood. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão "Entrar ou Cadastrar". <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão [Entrar com facebook](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#entrar-com-o-facebook) ou <br/> [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão [Entrar com Número do Celular](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#entrar-com-n%C3%BAmero-do-celular) ou <br/> [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) clica no botão [Entrar Usando Email e Senha](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#entrar-usando-email).| 
| Restrição 	| 1- [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) inserir seus dados corretamente |
| Exceção   	| 1 - Queda/Falta de conexão por parte do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou do Ifood. |
<br/>

###### Filtros de Busca
[Voltar ao índice](#Índice)

| Título    	| Filtros de Busca |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Tornar a [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) ainda mais precisa |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> Pós condição 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) recebe os resultados referentes à sua [busca](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca)<br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
| Recursos | 1 - Acesso à internet |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona um ou mais filtros <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona um dos resultados <br/> |
| Restrição | --- |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
<br/>

###### Histórico de Pedidos
[Voltar ao índice](#Índice)

| Título    	| Histórico de pedidos |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar histórico de [pedidos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) realizados pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)|
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> Pré-condição 3 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) estar logado <br/> Pré-condição 4 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) já ter realizado algum [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) <br/> Pós condição 1 - Histórico de [pedidos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) é mostrado na tela <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) inicia o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) com  sucesso no aparelho <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona a aba "Pedidos"|
| Restrição | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não realizou nenhum [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
<br/>

###### Informar troco
[Voltar ao índice](#Índice)

| Título    	| Informar troco |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Informar troco ao realizar pagamento|
| Contexto | Local - Qualquer local <br/> Tempo - Horário em que o restaurante desejado estiver aberto  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> Pré-condição 3 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) estar logado <br/> Pré-condição 4 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) já ter [adicionado um prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#adicionar-um-prato-ao-carrinho) <br/> Pós condição 1 - Troco do pagamento é informado  <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona o seu [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona a opção "Escolher [Forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento)"<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona pagar com dinheiro<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) informa se precisa de troco, caso não precise retorna ao menu de realização de pedido, caso precise clica na opção da necessidade de troco e informa o valor que será pago para o cálculo do troco pelo iFood<br/> Troco é informado com sucesso|
| Restrição | --- |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
<br/>

###### Limpar histórico de busca
[Voltar ao índice](#Índice)

| Título    	| Limpar histórico de busca |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Retirar todas [buscas](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) realizadas anteriormente da barra de [busca de restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#buscar-restaurante)|
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> Pré-condição 3 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) já ter realizado alguma [busca de restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#buscar-restaurante) <br/> Pós condição 1 - Histórico de busca não possui nenhum restaurante na barra de [busca de restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#buscar-restaurante) <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou visitante [acessa menu de configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#acessar-o-menu-de-configura%C3%A7%C3%B5es) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona a aba "Limpar histórico de busca" <br/> Histórico de busca é limpo com sucesso|
| Restrição | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não ter realizado [busca(s)](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#busca) |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
<br/>

###### Perfil
[Voltar ao índice](#Índice)

| Título    	| Perfil |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar e editar a informações pessoais e as informações durante o uso do [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Acessar o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) <br/> Pré-condição 2 - Ter [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) <br/> Pós condição 1 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) visualiza e edita as [configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#configura%C3%A7%C3%B5es) pessoais <br/> |
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos | 1 - Acesso à Internet <br/> 2 - Possuir [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) <br/> |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) realiza o login no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa a aba do [perfil](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#perfil) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) visualiza o histórico de pedidos <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa as [configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#configura%C3%A7%C3%B5es) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) edita dados pessoais <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) configura o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) <br/> |
| Restrição | --- |
| Exceção | 1- [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não possuir [cadastro](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#cadastro) no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) <br/> |
<br/>

###### Realizar pagamento
[Voltar ao índice](#Índice)

| Título | Realizar pagamento |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Realizar o [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) dos [pedidos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) que estão no [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho) |
| Contexto | Local - Qualquer local <br/> Tempo - Horário em que o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) estiver aberto <br/> Pré condição 1 - Adicionar lanche no [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho) <br/>  Pós Condição 1 - [Pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) ter sido realizado com sucesso. |
| Atores   | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta no [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) validada <br/> 3 - [Forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) válida |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona método de [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) (pelo [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) ou [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador))<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) insere os dados de [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) tem o [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) realizado com sucesso |
| Restrições | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não cadastrado no sistema, ou seja, como [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) <br/> 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) não possui [forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) válida aceita pelo [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) ou [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) |
| Exceções | 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) tem a [forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) inserida recusada |  
<br/>

###### Realizar Pedido
[Voltar ao índice](#Índice)

| Título | Realizar Pedido |
| -------- | ------------------------------------------------------------------------------- |
| Objetivo | Concluir as etapas de escolha de [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) e de [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) com seus [adicionais](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#adicional), assim como o [realizar pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pagamento).|
| Contexto | Local - Qualquer local <br/> Tempo - Horário em que o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) estiver aberto <br/> Pré condição 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) estar logado no sistema <br/> Pré condição 2 - [Adicionar prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#adicionar-um-prato-ao-carrinho) <br/> Pós Condição 1 - [Entrega](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entrega) do [prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) realizada pelo [entregador](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador). |
| Atores   | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [Entregador]((https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#entregador)) |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta no [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) validada <br/> 3 - [Forma de pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#formas-de-pagamento) válido |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) [realiza pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#realizar-pagamento) |
| Restrições | --- |
| Exceções | --- |  
<br/>

###### Recomendar restaurante
[Voltar ao índice](#Índice)

| Título | Recomendar restaurante (via lista de restaurantes) |
| -------- | ------------------------------------------------------------------------------- |
| Objetivo | Recomendar um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) não pertencente ao [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) para a sua inclusão na [lista de restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#lista-de-restaurante).|
| Contexto | Local - Qualquer local <br/> Tempo - Qualquer horário<br/> Pré condição 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)/ [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)  [acessar o aplicativo do iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#acessar-o-aplicativo-do-ifood) <br/> Pós Condição 1 - [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) é recomendado a ser incluido no [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). |
| Atores   | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à internet <br/> 2 - Conta no [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) validada <br/> |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acessa [lista de restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#lista-de-restaurante)<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)  clica no botão “Não encontrou”<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)  preenche nome e telefone do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)<br/>  [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)  clica em “Sugerir”<br/> [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) é recomendado a entrar na [lista de restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#lista-de-restaurante) do [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).|
| Restrições | --- |
| Exceções | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |  
<br/>

###### Sugerir Restaurantes
[Voltar ao índice](#Índice)

| Título | Sugerir restaurante (via configurações do perfil) |
| -------- | ------------------------------------------------------------------------------- |
| Objetivo | Sugerir um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) não cadastrado para à rede do [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). Pode ser feito votando em algum que já foi sugerido mas ainda não foi cadastrado, ou fazendo uma nova sugestão. |
| Contexto |  Local - Utilizando o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) <br/> Tempo - Qualquer tempo <br/> Pré condição 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) estar logado no sistema <br/> Pré Condição 2 - O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) deve entrar na aba do [perfil](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#perfil) <br/> O [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) deve entrar na aba de [configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#configura%C3%A7%C3%B5es). <br/> Pós Condição 1 - O [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) sugerido deve estar na lista de sugeridos. |
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)|
| Recursos | 1 - Acesso à internet <br/> 2 - Conta no [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) validada|
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) vota em algum [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) que já foi cadastrado, para aumentar sua popularidade e chances de ser cadastrado. <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) sugere um novo [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) não listado, colocando o nome e telefone do mesmo |
| Restrição |---|
| Exceção |---|
<br/>

###### Status do Pedido
[Voltar ao índice](#Índice)

| Título | Status do pedido |
| -------- | ------------------------------------------------------------------------------- |
| Objetivo | Permitir que o [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) acompanhe o status do seu [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) realizado|
| Contexto |  Local - Qualquer local <br/> Tempo - Qualquer tempo <br/> Pré condição 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) estar logado no sistema <br/> Pré Condição 2 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ter finalizado um [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido)<br/> Pós Condição 1 - Status do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) ser atualizado e mostrado na tela|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)|
| Recursos | 1 - Acesso à internet <br/> 2 - Conta no [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) validada|
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) finaliza [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido)<br/> [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) confirma que [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) foi recebido<br/> [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) atualiza status do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) para "sendo preparado"<br/> [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) atualiza status do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) para "pedido sair para entrega" |
| Restrição | --- |
| Exceção |1 - Falta de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) <br/> 2 - Problema no servidor pelo [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo)<br/> |
<br/>

###### Visualizar avaliações de um Restaurante
[Voltar ao índice](#Índice)

| Título    	| Visualizar avaliações de um restaurante |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) sobre um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> Pré-condição 3 - Perfil do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) existir no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo)<br/>Pré-condição 4 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) ter [visualizado perfil do restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#visualizar-perfil-de-um-restaurante) <br/>Pós condição 1 - [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) são mostradas na tela <br/> |
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) acessa a aba [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o)<br/> [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) são mostradas na tela com sucesso|
| Restrição | 1 - [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) não possui [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
<br/>

###### Visualizar Cardápio
[Voltar ao índice](#Índice)

| Título | Visualizar Cardápio |
| -------- | ------------------------------------------------------------------------------- |
| Objetivo | Possibilitar que o [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)/[visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) consigam visualizar o [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio) do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante), assim como as informações dos [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) nele presente. |
| Contexto |  Local - Utilizando o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) <br/> Tempo - Qualquer tempo <br/> Pré condição 1 - Ter acesso a internet. <br/> Pré Condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho. <br/> Pré Condição 2 - O [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)/[visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) deve já ter escolhido o [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante). <br/> Pós Condição 1 - Os [pratos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) do [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio) são mostrados na telas, do mesmo modo que suas informações. |
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) <br/> [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante)|
| Recursos | 1 - Acesso à internet <br/> 2 - Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) do [IFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).|
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [acessa o aplicativo do iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#acessar-o-aplicativo-do-ifood) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) |
| Restrição | --- |
| Exceção | 1 - Falta de conexão com a internet. |
<br/>

###### Visualizar lista de Restaurantes
[Voltar ao índice](#Índice)

| Título    	| Visualizar lista de restaurantes |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar lista de restaurantes |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/>Pós condição 1 - lista de restaurantes é mostrada na tela <br/> |
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) acessa o aplicativo<br/> lista de restaurantes é mostrada na tela |
| Restrição | --- |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
<br/>

###### Visualizar Resumo do Pedido no Pagamento
[Voltar ao índice](#Índice)

| Título    	| Visualizar Resumo do Pedido no Pagamento |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar as informações referentes ao [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido) realizado durante a realização do [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> Pré-condição 3 - Ter adicionado [prato(s)](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho) e ter realizado o [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido)<br/> Pós condição 1 - [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é direcionado para o [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento), são mostradas na tela  as formas de [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) e o resumo do [pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pedido)<br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) |
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) adiciona [prato(s)](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) ao [carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#carrinho).<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) seleciona "finalizar compra"<br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) é direcionado para [pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#pagamento) |
| Restrição | 1 - Ter [prato(s)](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#prato) no carrinho |
| Exceção | 1 - Falta de conexão com a internet|

###### Visualizar Perfil de um Restaurante
[Voltar ao índice](#Índice)

| Título    	| Visualizar perfil de um restaurante |
| -------- | ----------------------------------------------------------------------------- |
| Objetivo | Visualizar [cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio), [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) e informações sobre um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) |
| Contexto | Local - Qualquer local <br/> Tempo - A qualquer horário  <br/> Pré-condição 1 - Ter acesso a internet <br/> Pré-condição 2 - Ter o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) instalado no aparelho <br/> Pré-condição 3 - Perfil do [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) existir no [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo)<br/> Pós condição 1 - [Cardápio](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#card%C3%A1pio), abas de [avaliações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#avalia%C3%A7%C3%A3o) e informações são mostradas na tela <br/>|
| Atores | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
| Recursos | 1 - Acesso à Internet <br> 2- Possuir o [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) [iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) no celular |
| Episódios | [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) [acessa o aplicativo do iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-Cen%C3%A1rio#acessar-o-aplicativo-do-ifood) <br/> [Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [Visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) seleciona um [restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)|
| Restrição | 1 -  [Restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) possui perfil |
| Exceção | 1 - Problema de conexão com a internet pelo [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) e/ou [visitante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#visitante) |
