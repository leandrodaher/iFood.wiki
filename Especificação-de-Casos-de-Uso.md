# Histórico de Versão
|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  17/04/2018  | 0.1 | Abertura do documento | João Vitor  |
|  17/04/2018  | 0.2 | Adicionando as especificações dos casos de uso  | Lucas Gomes  |
|  27/05/2018  | 0.3 | Adicionando a ata de reunião | Paulo Lopes |
|  05/06/2018  | 0.4 | Atualização das especificações de casos de Uso | Martha Dantas, Paulo Lopes, Bruno Dantas, Diego Resende |
|  09/06/2018  | 1.0 | Adicionando novas especificações de casos de uso | Diego Resende |
---

#### Pré-Rastreabilidade
* [Ata de reunião](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Ata-de-Reuni%C3%A3o:-Especifica%C3%A7%C3%A3o-de-Uso)
---

#### Outras Versões
* [Versão 0.3](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Vers%C3%A3o-0.3)

## Índice
  [UC01 - Cadastrar-se no iFood.](#1-uc01---cadastrar-se-no-ifood)<br />
  [UC02 - Visualizar o descobrir.](#2-uc02---visualizar-o-descobrir)<br />
  [UC03 - Visualizar o Menu de Configurações](#3-uc03---visualizar-o-menu-de-configura%C3%A7%C3%B5es)<br />
  [UC04 - Buscar restaurante ou prato](#4-uc04---buscar-restaurante-ou-prato)<br />
  [UC05 - Configurar outras notificações](#5-uc05---configurar-outras-notifica%C3%A7%C3%B5es)<br />
  [UC06 - Visualizar avaliações de restaurantes](#6-uc06---visualizar-avalia%C3%A7%C3%B5es-de-restaurantes)<br />
  [UC07 - Sugerir restaurante](#7-uc07---sugerir-restaurante)<br />
  [UC08 - Recomendar restaurante (via lista de restaurantes)](#8-uc08--recomendar-restaurantevia-lista-de-restaurantes)<br />
  [UC09 - Adicionar restaurante aos favoritos](#9-uc09---adicionar-um-restaurante-aos-favoritos)<br />
  [UC10 - Trocar endereço](#10-uc10---trocar-endere%C3%A7o)<br />
  [UC11 - Adicionar um prato ao carrinho](#11-uc11---adicionar-um-prato-ao-carrinho)<br />
  [UC12 - Realizar Pedido](#12-uc12---realizar-pedido)<br />
  [UC13 - Realizar Pagamento](#13-uc13---realizar-pagamento)<br />
  [UC14 - Deslogar do aplicativo do iFood](#14-uc14---deslogar-do-aplicativo-do-ifood)<br />
  [UC15 - Visualizar histórico de pedidos](#15-uc15---visualizar-hist%C3%B3rico-de-pedidos)<br />
  [UC16 - Efetuar login no iFood](#16-uc16---efetuar-login-no-ifood)<br />
  [UC17 - Utilizar Filtros de Busca](#17-uc17---utilizar-filtros-de-busca)<br />
  [UC18 - Limpar histórico de Busca](#18-uc18---limpar-hist%C3%B3rico-de-busca)<br />
  [UC19 - Acessar Perfil de Usuário](#19-uc19---acessar-perfil-de-usu%C3%A1rio)<br />
  [UC20 - Visualizar Perfil de Restaurante](#20-uc20---visualizar-perfil-de-restaurante)<br />
  [UC21 - Listar Restaurantes nas Proximidades](#21-uc21---listar-restaurantes-nas-proximidades)<br />
  [UC22 - Acessar Termos de Uso do iFood](#22-uc22---acessar-termos-de-uso-do-ifood)<br />
  [UC23 - Acessar Informações de contato do iFood](#23-uc23---acessar-informa%C3%A7%C3%B5es-de-contato-do-ifood)<br />
  [UC24 - Visualizar lista de restaurantes](#24-uc24---visualizar-lista-de-restaurantes)<br />
  [UC25 - Visualizar restaurantes abertos](#25-uc25---visualizar-restaurantes-abertos)<br />
  [UC26 - Acrescentar adicionais ao pedido](#26-uc26---acrescentar-adicionais-ao-pedido)<br />
  [UC27 - Alterar dados pessoais](#27-uc27---alterar-dados-pessoais)<br />
  [UC28 - Visualizar histórico de endereços](#28-uc28---visualizar-histórico-de-endereços)<br />
  [UC29 - Aplicar voucher](#29-uc29---aplicar-voucher)<br />
  [UC30 - Inserir CPF/CNPJ](#30-uc30---inserir-cpfcnpj)<br />
  [UC31 - Visualizar Resumo do pedido](#31-uc31---visualizar-resumo-do-pedido)<br />
  [UC32 - Informar a necessidade de troco](#32-uc32---informar-a-necessidade-de-troco)<br />
  [UC33 - Visualizar lista de pratos](#33-uc33---visualizar-lista-de-pratos)<br />

## 1. UC01 - Cadastrar-se no iFood
[Voltar ao Índice](#Índice)

### 1.1 Descrição
Este caso de uso refere-se à criação uma conta pessoal por cada [visitante]().

### 1.2 Ator Principal
Visitante

### 1.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 1.4 Pós-condições
- Criação de conta pessoal por conta do visitante no iFood

### 1.5 Fluxo de Eventos
#### 1.5.1 Fluxo principal
<ol>
    <li>Visitante acessa o aplicativo do iFood</li>
    <li>Visitante clica no menu ícone "Eu"</li>
    <li>Visitante clica em "Entrar ou cadastrar"</li>
    <li>Visitante clica em "Quero me cadastrar"</li>
    <li>Visitante clica em "Entrar com o Facebook"[FA01] [FA02]</li>
    <li>Visitante é redirecionado para o Facebook _caso esteja logado em sua conta do Facebook o visitante já é cadastrado no iFood_</li>
    <li>Visitante realiza login no Facebook</li>
    <li>Visitante permite o iFood utilizar suas informações do Facebook</li>
    <li>Visitante é redirecionado para seu perfil</li>
</ol>

#### 1.5.2 Fluxo Alternativo FA01: Entrar com número de celular
<ol>
    <li>Visitante clica no botão "Entrar com o Número do Celular".[FE01]</li>
    <li>Visitante é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular.</li>
    <li>Visitante recebe uma sms no número de celular informado com um código de login.</li>
<li>Visitante é redirecionado para uma aba no Ifood para inserir o código recebido.</li>
    <li>Visitante é redirecionado para o seu perfil.</li>
</ol>

#### 1.5.3 Fluxo Alternativo FA02: Entrar com email
<ol>
    <li>Visitante preenche os campos: nome, telefone, email e senha. [FE01]</li>
    <li>Visitante clica em "Criar conta".</li>
    <li>Visitante recebe mensagem de criação de conta no iFood em seu email.</li>
    <li>Visitante é redirecionado para o seu perfil.</li>
</ol>

#### 1.5.4 Fluxo de Exceção FE01: Campos preenchidos incorretamente
<ol>
    <li>Visitante preenche os campos de forma incorreta</li>
    <li>O campo é limpo</li>
    <li>Volta para os passos 1 do [FA01] ou 2 do [FA02].</li>
</ol>
<br />

## 2 UC02 - Visualizar o descobrir
[Voltar ao Índice](#Índice)

### 2.1 Descrição
Este caso de uso refere-se ao acesso do filtro descobrir pelo [visitante]() ou [usuário]().

### 2.2 Ator Principal
[Visitante]()/[usuário]()

### 2.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 2.4 Pós-condições
- Visualização da lista sugerida pelo iFood com o filtro descobrir

### 2.5 Fluxo de Eventos
#### 2.5.1 Fluxo principal
<ol>
    <li>Visitante acessa o aplicativo do iFood</li>
    <li>Visitante clica no menu ícone "Descobrir"</li>
    <li>Visitante é redirecionado para lista sugerida pelo iFood com o filtro descobrir[FE01]</li>
</ol>
<br />

#### 2.5.2 Fluxo de Exceção FE01: Lista sugerida pelo iFood não é mostrada corretamente
<ol>
    <li>Visitante recarrega aplicativo.</li>
    <li>Volta para o passo 2 do fluxo principal</li>
</ol>
<br />

## 3 UC03 - Visualizar o menu de configurações
[Voltar ao Índice](#Índice)

### 3.1 Descrição
Este caso de uso refere-se ao acesso do menu de configurações pelo [visitante]() ou [usuário]().

### 3.2 Ator Principal
[Visitante]()/[usuário]()

### 3.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 3.4 Pós-condições
- Visualização do menu de configurações pessoais

### 3.5 Fluxo de Eventos
#### 3.5.1 Fluxo principal
<ol>
    <li>Visitante ou usuário acessa o aplicativo do iFood</li>
    <li>Visitante ou usuário clica no ícone "Eu"</li>
    <li>Visitante ou usuário [FE01]</li>
    <li>Usuário clica no botão "configurações", que possui a forma de uma engrenagem.</li>
    <li>Menu de configurações é acessado com sucesso</li>
</ol>
<br />

#### 3.5.2 Fluxo de Exceção FE01: Menu de configurações não é carregado
<ol>
    <li>Visitante recarrega aplicativo.</li>
    <li>Volta para o passo 2 do fluxo principal</li>
</ol>
<br />

## 4 UC04 - Buscar restaurante ou prato
[Voltar ao Índice](#Índice)

### 4.1 Descrição
Este caso de uso refere-se a busca de restaurante ou prato pelo [visitante]() ou [usuário]().

### 4.2 Ator Principal
[Visitante]()/[usuário]()

### 4.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 4.4 Pós-condições:
- Visualização dos restaurantes ou pratos pesquisados

### Fluxo de Eventos
#### 4.5.1 Fluxo principal
<ol>
    <li>Visitante ou usuário acessa o aplicativo do iFood</li>
    <li>Visitante ou usuário acessa o campo de pesquisa</li>
    <li>Visitante ou usuário insere palavras-chave de sua pesquisa[FA01]</li>
    <li>Visitante ou usuário visualiza o restaurante ou prato resultante ou da pesquisa[FE01]</li>
</ol>
<br />

#### 4.5.2 Fluxo de Exceção FE01: Prato ou resultante não existente
<ol>
    <li>Visitante ou usuário recebe mensagem da inexistência do prato ou restaurante.</li>
    <li>Volta para o passo 2 do fluxo principal</li>
</ol>

#### 4.5.3 Fluxo Alternativo FA01: O visitante ou usuário desiste da pesquisa
<ol>
    <li>Visitante ou usuário não confirma a pesquisa de restaurante ou prato.</li>
    <li>O restaurante ou prato não é pesquisado</li>
</ol>
<br />

## 5 UC05 - Configurar outras notificações
[Voltar ao Índice](#Índice)

### 5.1 Descrição
Este caso de uso refere-se a configuração de outra notificação pelo [usuário]().

### 5.2 Ator Principal
[usuário]()

### 5.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Possuir conta no iFood

### 5.4 Pós-condições
- Configurações de outras notificações por parte do usuário

### 5.5 Fluxo de Eventos
#### 5.5.1 Fluxo principal
<ol>
    <li>Visitante ou usuário acessa o aplicativo do iFood</li>
    <li>Visitante ou usuário clica no ícone "Eu"</li>
    <li>Visitante ou usuário [FE01]</li>
    <li>Usuário clica no botão "configurações", que possui a forma de uma engrenagem.</li>
    <li>Usuário clica em "notificações"</li>
    <li>Usuário ativa ou desativa as "notificações"</li>
</ol>
<br />

## 6 UC06 - Visualizar avaliações de restaurantes
[Voltar ao Índice](#Índice)

### 6.1 Descrição
Permite que o usuário e/ou visitante  possa visualizar todas as avaliações que já foram feitas

### 6.2 Ator Principal
Usuários e Visitantes

### 6.3 Pré-condições
- Ter acesso a internet
- Ter o aplicativo instalado no aparelho
- Perfil do restaurante existir no aplicativo
- Usuário ou visitante ter visualizado perfil do restaurante

### 6.4 Pós-condições
- Avaliações do restaurante são mostradas na tela

### 6.5 Fluxo de Eventos
#### 6.5.1 Fluxo principal
<ol>
    <li>O Usuário e/ou visitante inicia o aplicativo</li>
    <li>O Usuário e/ou visitante seleciona o restaurante</li>
    <li>O Usuário e/ou visitante acessa a aba de avaliações do restaurante</li>
    <li>As avaliações feitas são mostradas para o usuário e/ou visitante</li>
</ol>
<br />

#### 6.5.2 Fluxo Alternativo FA01: Acessar Carrinho
<ol>
<li>O usuário e/ou visitante clica no ícone do carrinho.</li>
    <li>O usuário e/ou visitante sai da página com avaliações.</li>
</ol>
<br />

#### 6.5.3 Fluxo Alternativo FA02: Voltar para a página anterior
<ol>
<li>O usuário e/ou visitante clica no ícone para voltar à página anterior.</li>
<li>O usuário e/ou visitante retorna a página com a lista de restaurantes.</li>
</ol>
<br />

## 7 UC07 - Sugerir restaurante (via configurações do perfil)
[Voltar ao índice](#Índice)

### 7.1 Descrição
Permite que o usuário possa sugerir novos restaurantes pré-selecionados pelo aplicativo por meio de votação ou sugerindo um novo restaurante não citado pelo aplicativo 

### 7.2 Ator Principal
Usuários

### 7.3 Pré-condições
- Usuário estar logado no sistema.
- O Usuário deve entrar na aba do perfil.
- O Usuário deve entrar nas de configurações.

### 7.4 Pós-condições
- O aplicativo retorna uma mensagem de confirmação da sugestão

### 7.5 Fluxo de Eventos
#### 7.5.1 Fluxo principal
<ol>
<li>O usuário acessa a página de perfil.</li>
<li>O usuário acessa as configurações.</li>
<li>O usuário clica em sugerir restaurantes.</li>
<li>O usuário vota em um restaurante sugerido pelo aplicativo.</li>
<li>O usuário sugere um novo restaurante informando email, nome do estabelecimento e contato</li>
</ol>
<br />

#### 7.5.2 Fluxo Alternativo FA01: Busca restaurante
<ol>
<li>O usuário busca um restaurante para votar.</li>
    <li>O usuário vota no restaurante buscado.</li>
</ol>

#### 7.5.3 Fluxo Alternativo FA02: Voltar para a página anterior
<ol>
<li>O usuário clica no ícone para voltar à página anterior.</li>
<li>O usuário retorna a página de configurações..</li>
</ol>
<br />

## 8 UC08 - Recomendar restaurante(via lista de restaurantes)
[Voltar ao índice](#Índice)

### 8.1 Descrição
Permite que o usuário possa sugerir novos restaurantes direto da lista dos restaurantes

### 8.2 Ator Principal
Usuários

### 8.3 Pré-condições
- Usuário deve iniciar o aplicativo.
- Usuário estar logado no sistema.
- O Usuário deve entrar nas de configurações.

### 8.4 Pós-condições
- Restaurante é recomendado a ser incluído no iFood.

### 8.5 Fluxo de Eventos
#### 8.5.1 Fluxo principal
<ol>
<li>O usuário inicia aplicação.</li>
<li>O usuário visualiza a lista de restaurantes.</li>
<li>O usuário clica em sugerir restaurante.</li>
<li>O usuário vota em um restaurante sugerido.</li>
<li>O usuário sugere um novo restaurante.</li>
</ol>
<br />

#### 8.5.2 Fluxo Alternativo FA01: Inserir localização manualmente
<ol>
    <li>O usuário busca um restaurante para votar.</li>
    <li>O usuário vota no restaurante buscado.</li>
</ol>
<br />

#### 8.5.3 Fluxo Alternativo FA02: Voltar para a página anterior
<ol>
<li>O usuário clica no ícone para voltar à página anterior.</li>
<li>O usuário retorna a página de configurações.</li>
</ol>
<br />

## 9 UC09 - Adicionar um restaurante aos favoritos
[Voltar ao índice](#Índice)

### 9.1 Descrição
Permite que o usuário adicione um restaurante à sua lista de favoritos.

### 9.2 Ator Principal
Usuário

### 9.3 Pré-condições
- Usuário deve iniciar o aplicativo.
- Usuário deve estar cadastrado no sistema.
- Usuário deve estar logado no sistema.
- O Usuário deve estar na página do restaurante que deseja favoritar.

### 9.4 Pós-condições
-  Restaurante adicionado à lista de favoritos.

### 9.5 Fluxo de Eventos
#### 9.5.1 Fluxo principal
<ol>
<li>O usuário inicia aplicação.</li>
<li>O usuário busca o restaurante desejado.</li>
<li>O usuário acessa a página do restaurante que deseja favoritar.</li>
<li>O usuário clica no botão "Favoritar restaurante", que possui a forma de um coração.</li>
<li>O restaurante é adicionado à lista de favoritos do usuário.</li>
</ol>
<br />

#### 9.5.2 Fluxo Alternativo FA01: Selecionar restaurante na lista
<ol>
<li>O usuário visualiza a lista de restaurantes próximos.</li>
<li>O usuário acessa a página do restaurante que deseja favoritar.</li>
<li>O usuário clica no botão "Favoritar restaurante", que possui a forma de um coração.</li>
<li>O restaurante é adicionado à lista de favoritos do usuário.</li>
</ol>
<br />

## 10 UC10 - Trocar endereço
[Voltar ao Índice](#Índice)

### 10.1 Descrição
Este caso de uso refere-se à trocar a localização atual do [visitante]() ou [usuário]().

### 10.2 Ator Principal
Visitante ou Usuário.

### 10.3 Pré-condições
- Possuir o aplicativo do iFood instalado.
- Conexão estável com a internet.

### 10.4 Pós-condições
- Sistema respondendo coerentemente com a localização inserida.

### 10.5 Fluxo de Eventos
#### 10.5.1 Fluxo principal
<ol>
    <li> Visitante ou usuário acessa o aplicativo do iFood</li>
    <li> Visitante ou usuário clica no ícone "TROCAR"</li>
    <li> Visitante ou usuário seleciona a opção “Usar minha localização”</li>
    <li> Localização é trocada usando GPS do aparelho</li>
</ol>

#### 10.5.2 Fluxo Alternativo FA01: Inserir endereço manualmente
<ol>    
<li> Visitante ou usuário seleciona a opção "Inserir endereço".</li>
    <li> Visitante ou usuário coloca seu CEP para ajudar, ou vai diretamente preencher os campos: estado, cidade, endereço, número.</li>
    <li> Visitante ou usuário seleciona o endereço sugerido pelo aplicativo.</li>
    <li> Localização é trocada.</li>
</ol>

#### 10.5.3 Fluxo Alternativo FA02: Utilizar últimos endereços utilizados
<ol>
    <li>Visitante ou usuário seleciona dentre os endereços listados na tabela “Últimos endereços usados”</li>
    <li>Localização é trocada.</li>
<br />

## 11 UC11 - Adicionar um prato ao carrinho
[Voltar ao Índice](#Índice)

### 11.1 Descrição
Após a escolha do [prato]() desejado o [usuário]()/[visitante]() envia-o para o [carrinho]() .

### 11.2 Ator Principal
[Usuário]()/[visitante]()

### 11.3 Pré-condições
- Possuir o [aplicativo]() do [iFood]() instalado
- Conexão estável com a internet

### 11.4 Pós-condições
- Adição dos [pratos]() no [carrinho]().

### 11.5 Fluxo de Eventos
#### 11.5.1 Fluxo principal
<ol>
<li> Visitante/usuário acessa o aplicativo do iFood.</li>
    <li> Visitante/usuário visualiza a lista de restaurantes.</li>
    <li> Visitante/usuário seleciona um restaurante desejado.</li>
    <li> Visitante/usuário visualiza o cardápio do restaurante.</li>
    <li> Visitante/usuário seleciona prato desejado.</li>
    <li> Visitante/usuário adiciona os adicionais.</li>
    <li> Visitante/usuário visualiza o prato e o valor total.</li>
    <li> Visitante/usuário seleciona o botão “adicionar ao carrinho”.</li>
    <li> Visitante/usuário é encaminhado para a página do carrinho.</li>
    <li> Visitante/usuário visualiza todos os pratos escolhidos.</li>
    <li> Visitante/usuário visualiza o valor total com a taxa de entrega.</li>
</ol>

#### 11.5.2 Fluxo Alternativo FA01: Adicionar mais itens ao carrinho
<ol>
<li> Visitante/usuário após já terem escolhido o primeiro prato, clica no botão “Adicionar mais itens”.</li>
    <li> Visitante/usuário seleciona outro restaurante ou prato.</li>
    <li> Visitante/usuário adiciona os adicionais.</li>
    <li> Visitante/usuário visualiza o prato e o valor total.</li>
    <li> Visitante/usuário seleciona o botão “adicionar ao carrinho”.</li>
<li> Visitante/usuário visualiza todos os pratos escolhidos.</li>
    <li> Visitante/usuário visualiza o valor total com a taxa de entrega.</li>
</ol>

#### 11.5.3 Fluxo Alternativo FA02: Altera quantidade dos pratos
<ol>
<li> Visitante/usuário enviar o prato desejado ao carrinho.</li>
    <li> Visitante/usuário seleciona o botão de “+”, para adicionar mais um prato do mesmo, ou clica no botão de “-”, para retirar o prato.</li>
    <li> O valor total dos pratos é alterado automaticamente.</li>
</ol>
<br />

## 12 UC12 - Realizar Pedido
[Voltar ao índice](#Índice)

### 12.1 Descrição
Concluir as etapas de escolha de restaurante e de pratos com seus adicionais, assim como o realizar pagamento. 

### 12.2 Ator Principal
Usuários

### 12.3 Pré-condições
- Usuário estar logado no sistema.
- Adicionar prato ao carrinho
- O Usuário deve entrar nas de configurações.

### 12.4 Pós-condições
-  Entrega do prato pedido realizada pelo entregador.

### 12.5 Fluxo de Eventos
#### 12.5.1 Fluxo principal
<ol>
<li> O usuário seleciona o prato.</li>
<li> O usuário adiciona o prato ao carrinho.</li>
<li> O usuário escolhe a forma de pagamento.</li>
<li> O usuário finaliza o pagamento.</li>
<li> O aplicativo apresenta status do pedido.</li>
</ol>

#### 12.5.2 Fluxo Alternativo FA01:  Adicionar comentário ao pedido
<ol>
<li> O usuário adiciona comentário ao pedido.</li>
    <li> Voltar para o passo [FP04].</li>
</ol>

#### 12.5.3 Fluxo de Exceção FE01: Restaurante fechado
<ol>
<li> O usuário escolhe o restaurante fora do horário de funcionamento.</li>
    <li> O aplicativo avisa ao usuário que o restaurante está fora do horário de funcionamento.</li>
</ol>
<br />

## 13 UC13 - Realizar Pagamento
[Voltar ao índice](#Índice)

### 13.1 Descrição
O usuário realiza o pagamento dos pratos que estão no carrinho. 

### 13.2 Ator Principal
Usuários

### 13.3 Pré-condições
- Possuir pratos no carrinho.

### 13.4 Pós-condições
-  Pagamento ter sido realizado com sucesso.

### 13.5 Fluxo de Eventos
#### 13.5.1 Fluxo principal
<ol>
<li> O usuário escolhe a forma de pagamento.</li>
<li> O Usuário insere os dados necessários da forma escolhida para o pagamento.</li>
<li> O pagamento é processado.</li>
<li> O aplicativo informa a aceitação da forma de pagamento.</li>
</ol>

#### 13.5.2 Fluxo Alternativo FA01: Cancela o pedido
<ol>
<li> O usuário desiste do pagamento do pedido.</li>
<li> O usuário remove os pedidos do carrinho.</li>
</ol>

#### 13.5.3 Fluxo de Exceção FE01: Pagamento não autorizado
<ol>
<li> O aplicativo retorna uma mensagem para escolha de outra forma de pagamento</li>
<li> O usuário retorna à página anterior para escolha de outra forma de pagamento.</li>
</ol>
<br />
## 14 UC14 - Deslogar do aplicativo do iFood
[Voltar ao índice](#Índice)

### 14.1 Descrição
Esse caso de uso se refere ao encerramento da sessão do usuário no aplicativo do iFood.

### 14.2 Ator Principal
[Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).

### 14.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Usuário estar logado no sistema.

### 14.4 Pós-condições
- Usuário possui sua sessão encerrada no aplicativo.

### 14.5 Fluxo de Eventos
#### 14.5.1 Fluxo Principal
<ol>
<li> Usuário acessa o menu de configurações, clicando em sua foto ou avatar.</li>
<li> Usuário seleciona a aba "configurações".</li>
<li> Usuário clica em "sair".</li>
<li> O aplicativo redireciona o usuário para o menu de configurações com a sessão encerrada.</li>
</ol>

#### 14.5.2 Fluxo Alternativo [FA01] - Cancelar o encerramento de sessão
<ol>
<li> Usuário desiste de encerrar a sessão.</li>
<li> Usuário continua logado no aplicativo.</li>
</ol>

#### 14.5.2 Fluxo de Exceção [FE01] - Falta de conexão com internet
<ol>
<li> O aplicativo retorna uma mensagem de erro.</li>
<li> Usuário tem sua sessão encerrada pelo aplicativo.</li>
</ol>
<br />

## 15. UC15 - Visualizar histórico de pedidos
[Voltar ao índice](#Índice)

### 15.1 Descrição
Esse caso de uso se refere ao encerramento da sessão do usuário no aplicativo do iFood.

### 15.2 Ator Principal
[Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio).

### 15.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Usuário estar logado no sistema.

### 15.4 Pós-condições
- Usuário possui sua sessão encerrada no aplicativo.

### 15.5 Fluxo de Eventos
#### 15.5.1 Fluxo Principal
<ol>
<li> Usuário acessa o menu de configurações, clicando em sua foto ou avatar.</li>
<li> Usuário seleciona a aba "pedidos".</li>
<li> O aplicativo redireciona o usuário para uma página com todos os seus pedidos.</li>
</ol>

#### 15.5.2 Fluxo Alternativo [FA01] - Usuário não possui nenhum pedido realizado
<ol>
<li> Usuário acessa o histórico de pedidos.</li>
<li> Aplicativo envia mensagem informando que o usuário não possui pedidos.</li>
</ol>
<br />

## 16 UC16 - Efetuar login no iFood
[Voltar ao índice](#Índice)

### 16.1 Descrição
Este caso de uso trata do acesso do [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio) à sua conta pessoal, criada por ele por meio do cadastro.

### 16.2 Ator Principal
[Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)

### 16.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 16.4 Pós-condições
- Acesso do usuário à sua conta pessoal no iFood.

### 16.5 Fluxo de Eventos
#### 16.5.1 Fluxo Principal
<ol>
<li> Usuário acessa o aplicativo do iFood.</li>
<li> Usuário acessa aba de “Perfil”.</li>
        <li> Usuário clica em "Entrar ou cadastrar".</li>
        <li> Usuário clica em "Entrar com o Facebook".</li>
        <li> Usuário é redirecionado para o Facebook _caso esteja logado em sua conta do Facebook o visitante já é logado no iFood_.</li>
        <li> Usuário realiza login no Facebook.</li>
        <li> Usuário permite o iFood utilizar suas informações do Facebook.</li>
        <li> Usuário é redirecionado para seu perfil.</li>
</ol>

#### 16.5.2 Fluxo Alternativo [FA01] - Entrar com número de celular
<ol>
        <li> Usuário clica no botão "Entrar com o Número do Celular".</li>
        <li> Usuário é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular.</li>
        <li> Usuário recebe uma sms no número de celular informado com um código de login.</li>
        <li> Usuário é redirecionado para uma aba no Ifood para inserir o código recebido.</li>
        <li> Usuário é redirecionado para o seu perfil.</li>
</ol>

#### 16.5.3 Fluxo Alternativo [FA02] - Entrar com email
<ol>
        <li> Visitante preenche os campos: email e senha.</li>
        <li> Visitante clica em “Login”.</li>
        <li> Visitante é redirecionado para o seu perfil.</li>
</ol>

#### 16.5.4 Fluxo de Exceção [FE01] - Email não cadastrado
<ol>
        <li> O sistema mostra mensagem de email/senha incorretos.</li>
        <li> Os campos são limpos.</li>
        <li> Volta para o passo 1 do FA02.</li>
</ol>

#### 16.5.5 Fluxo de Exceção [FE02] - Senha incorreta
<ol>
        <li> O sistema mostra mensagem de email/senha incorretos.</li>
        <li> Os campos são limpos.</li>
        <li> Volta para o passo 1 do FA02.</li>
</ol>
<br />

## 17 UC17 - Utilizar Filtros de Busca
[Voltar ao Índice](#Índice)

### 17.1 Descrição
Este caso de uso refere-se ao uso pelo [visitante]() ou [usuário]() dos filtros de busca básicos e avançados disponíveis.

### 17.2 Ator Principal
Visitante ou [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)

### 17.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 17.4 Pós-condições
- Resultados da busca são disponibilizados ao usuário, se existirem

### 17.5 Fluxo de Eventos
#### 17.5.1 Fluxo Principal
<ol>
<li> Usuário acessa o aplicativo do iFood.</li>
<li> Usuário seleciona um dos filtros predefinidos.</li>
<li> Sistema disponibiliza resultados da busca.</li>
</ol>

#### 17.5.2 Fluxo Alternativo [FA01] - Utilizar filtros personalizados
<ol>
        <li> Usuário acessa o campo de busca.</li>
        <li> Usuário clica no ícone de filtros personalizados.</li>
        <li> Usuário personaliza sua busca baseado em ordenação, opções de entrega, formas de pagamento e tipo de cozinha.</li>
        <li> Sistema disponibiliza resultados da busca.</li>
</ol>
<br />

## 18 UC18 - Limpar Histórico de Busca
[Voltar ao Índice](#Índice)

### 18.1 Descrição
Este caso de uso trata da exclusão de dados de buscas anteriores pelo [visitante]() ou [usuário]().

### 18.2 Ator Principal
Visitante ou [usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)

### 18.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 18.4 Pós-condições
- Os dados de buscas anteriores são excluídos

### 18.5 Fluxo de Eventos
#### 18.5.1 Fluxo Principal
<ol>
<li> Usuário acessa o aplicativo do iFood.</li>
<li> Usuário acessa menu de configurações.</li>
    <li> Usuário clica em “Limpar histórico de busca”.</li>
    <li> Sistema limpa histórico de busca.</li>
</ol>
<br />

## 19 UC19 - Acessar Perfil de Usuário
[Voltar ao Índice](#Índice)

### 19.1 Descrição
Este caso de uso destina-se à visualização e edição de dados pessoais pelo [usuário]().

### 19.2 Ator Principal
[Usuário](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#usu%C3%A1rio)

### 19.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 19.4 Pós-condições
- Dados pessoais são visualizados e alterados.

### 19.5 Fluxo de Eventos
#### 19.5.1 Fluxo Principal
<ol>
   <li> Usuário acessa o aplicativo do iFood.</li>
   <li> Usuário acessa aba de “Perfil”.</li>
   <li> Usuário visualiza suas informações.</li>
</ol>

#### 19.5.2 Fluxo Alternativo FA01: Editar dados pessoais
<ol>
   <li> Usuário acessa as configurações.</li>
   <li> Usuário edita dados pessoais.</li>
   <li> Sistema altera dados pessoais do usuário.</li>
</ol>

#### 19.5.3 Fluxo Alternativo FA02: Editar dados pessoais
<ol>
   <li> Usuário visualiza o histórico da avaliações feitas por ele.</li>
</ol>

#### 19.5.4 Fluxo de Exceção [FE01] - Dados inseridos de forma incorreta
<ol>
   <li> O sistema mostra mensagem de dados incorretos.</li>
   <li> Os campos são limpos.</li>
   <li> Volta para o passo 1 do fluxo principal.</li>
</ol>
<br />

## 20 UC20 - Visualizar Perfil de Restaurante
[Voltar ao índice](#Índice)

### 20.1 Descrição
Visualização do cardápio do restaurante escolhido.

### 20.2 Ator Principal
Usuários/Visitantes

### 20.3 Pré-condições
- Restaurantes nas proximidades terem sido listados

### 20.4 Pós-condições
-  Perfil de restaurante ser acessado.
-  Cardápio ser apresentado na tela.

### 20.5 Fluxo de Eventos
#### 20.5.1 Fluxo principal
<ol>
<li> O usuário/visitante abre o aplicativo.</li>
<li> O Usuário/visitante visualiza lista de restaurantes.</li>
<li> O Usuário/visitante seleciona um restaurante.</li>
<li> Perfil de restaurante é  acessado.</li>
<li> Lista dos pratos é mostrada na tela.</li>
</ol>

#### 20.5.2 Fluxo Alternativo FA01: Visualizar avaliações
<ol>
<li> Usuário/visitante seleciona aba de avaliações do restaurante.</li>
</ol>

#### 20.5.3 Fluxo Alternativo FA02: Visualizar Informações
<ol>
<li> Usuário/visitante seleciona aba de informações do restaurante.</li>
</ol>

#### 20.5.4 Fluxo de Exceção FE01: Erro na apresentação do Perfil de Restaurantes
<ol>
<li> O aplicativo retorna uma mensagem de erro.</li>
<li> Usuário/visitante retorna para a lista de restaurantes.</li>
<li> Voltar para passo [FP03].</li>
</ol>
<br />

## 21 UC21 - Listar restaurantes nas proximidades
[Voltar ao índice](#Índice)

### 21.1 Descrição
O aplicativo deve localizar os restaurantes cadastrados próximos ao usuário/visitante  e listá los na tela principal.

### 21.2 Ator Principal
Usuários/Visitantes

### 21.3 Pré-condições
- Ter acesso ao sistema de GPS do aparelho.
- Está numa região onde o Ifood já possui restaurantes cadastrados

### 21.4 Pós-condições
-  Ser mostrado a lista de todos os restaurante nas proximidades

### 21.5 Fluxo de Eventos
#### 21.5.1 Fluxo principal
<ol>
<li> O usuário/visitante abre o aplicativo.</li>
<li> O usuário/visitante escolhe informar localização via GPS do seu aparelho.</li>
<li> São listados os restaurantes em duas listas, disponíveis e não disponíveis.</li>
</ol>

#### 21.5.2 Fluxo Alternativo FA01:
<ol>
<li> O usuário/visitante escolhe informar localização inserindo manualmente o endereço.</li>
<li> São listados os restaurantes em duas listas, disponíveis e não disponíveis.</li>
</ol>

#### 21.5.3 Fluxo Alternativo FA02:
<ol>
<li> O usuário/visitante escolhe informar localização pelo histórico de endereços.</li>
<li> O usuário faz login.</li>
<li> O usuário escolhe um endereço já cadastrado em seu perfil.</li>
<li> São listados os restaurantes em duas listas, disponíveis e não disponíveis.</li>
</ol>

#### 21.5.4 Fluxo Alternativo FA03:
<ol>
<li> O usuário/visitante escolhe informar localização pelo histórico de endereços.</li>
<li> O visitante faz cadastro.</li>
<li> Voltar para [FP02] ou [FA02]</li>
</ol>

#### 21.5.5Fluxo de Exceção FE01:** Restaurantes não são encontrados
<ol>
<li> O aplicativo retorna uma mensagem que não encontro nenhum restaurante.</li>
<li> Voltar para passo [FP02].</li>
</ol>

<br />

## 22 UC22 - Acessar Termos de Uso do ifood
[Voltar ao índice](#Índice)

### 22.1 Descrição
O aplicativo deve disponibilizar as informações de termos e condições do aplicativo.

### 22.2 Ator Principal
Usuários/Visitantes

### 22.3 Pré-condições
- Acesso à internet

### 22.4 Pós-condições
-  Termos e condições mostrado na tela

### 22.5 Fluxo de Eventos
#### 22.5.1 Fluxo principal
<ol>
<li> O usuário/visitante abre o aplicativo.</li>
<li> O Usuário/visitante acessa as configurações.</li>
<li> O Usuário/visitante seleciona a opção "termos de uso"[FA01].</li>
<li> Termos e condições são exibidas na tela.</li>
</ol>

#### 22.5.2 Fluxo Alternativo FA01: Acessar outras opções.
<ol>
<li> Usuário/visitante seleciona seleciona outra opção nas configurações.</li>
</ol>

#### 22.5.3 Fluxo de Exceção FE01: Acesso aos termos de uso sem internet.
<ol>
<li> O aplicativo retorna uma mensagem de erro.</li>
<li> Usuário/visitante retorna para as configurações.</li>
</ol>
<br />

## 23 UC23 - Acessar Informações de contato do iFood
[Voltar ao índice](#Índice)

### 23.1 Descrição
O aplicativo deve disponibilizar acesso para contato com o ifood.

### 23.2 Ator Principal
Usuários/Visitantes

### 23.3 Pré-condições
- Acesso à internet
- e-mail válido
- Número de telefone

### 23.4 Pós-condições
-  Solicitação enviada com sucesso 

### 23.5 Fluxo de Eventos
#### 23.5.1 Fluxo principal
<ol>
<li> O usuário/visitante abre o aplicativo.</li>
<li> O Usuário/visitante acessa as configurações.</li>
<li> O Usuário/visitante seleciona a opção "Fale conosco"[FA01].</li>
<li> O Usuário/visitante seleciona se o assunto é sobre o cliente ou restaurante.</li>
<li> O Usuário/visitante seleciona para enviar uma nova solicitação[FA02].</li>
<li> O Usuário/visitante insere seus dados junto com sua solicitação para o ifood.</li>
</ol>

#### 23.5.2 Fluxo Alternativo FA01: Acessar outras opções.
<ol>
<li> Usuário/visitante seleciona seleciona outra opção nas configurações.</li>
</ol>

#### 23.5.3 Fluxo Alternativo FA02: Acessar dúvidas com respostas pré definidas.
<ol>
<li> Usuário/visitante seleciona seleciona dúvidas mais comuns com respostas já definidas.</li>
</ol>

#### 23.5.3 Fluxo de Exceção FE01: Acesso aos termos de uso sem internet.
<ol>
<li> O aplicativo retorna uma mensagem de erro.</li>
<li> Usuário/visitante retorna para as configurações.</li>
</ol>
<br />


## 24 UC24 - Visualizar lista de restaurantes
[Voltar ao índice](#Índice)

### 24.1 Descrição
O aplicativo deve disponibilizar uma lista de restaurantes disponíveis, informando se esse está aberto e também mostrar os restaurantes mais próximos a localização inserida pelo usuário.

### 24.2 Ator Principal
Usuários/Visitantes

### 24.3 Pré-condições
- Acesso à internet

### 24.4 Pós-condições
-  Lista de restaurantes é visualizada com sucesso 

### 24.5 Fluxo de Eventos
#### 24.5.1 Fluxo principal
<ol>
<li> O usuário/visitante abre o aplicativo.</li>
<li> O Usuário/visitante define a sua localização[FA01].</li>
<li> Lista de restaurantes é visualizada, com diferenciação de restaurantes abertos e fechados.</li>
</ol>

#### 24.5.2 Fluxo Alternativo FA01: Acessar outras opções.
<ol>
<li> Usuário/visitante visualiza restaurantes próximos a sua localização atual.</li>
</ol>

#### 24.5.3 Fluxo de Exceção FE01: Acesso aos termos de uso sem internet.
<ol>
<li> O aplicativo retorna uma mensagem de erro.</li>
<li> Usuário/visitante se mantém no menu inicial do aplicativo.</li>
</ol>
<br />

## 25. UC25 - Visualizar Restaurantes Abertos
[Voltar ao Índice](#Índice)

### 25.1 Descrição
O aplicativo deve destacar os restaurantes que estão abertos.

### 25.2 Ator Principal
Visitante e usuário

### 25.3 Pré-condições
- Possuir acesso a internet 
- Permitir o acesso do aplicativo ao gps do celular

### 25.4 Pós-condições
- O aplicativo cria uma lista dos restaurantes abertos separando dos fechados

### 25.5 Fluxo de Eventos
#### 25.5.1 Fluxo principal
<ol>
    <li>Visitante acessa o aplicativo do iFood[FA01]</li>
    <li>O aplicativo exibe os restaurantes abertos como destaque</li>

#### 25.5.2 Fluxo Alternativo FA01: Aplicativo não tem acesso ao gps do celular
- O aplicativo não exibe os restaurantes</li>
<br />

## 26 UC26 - Acrescentar adicionais ao pedido
[Voltar ao índice](#Índice)

### 26.1 Descrição
O aplicativo deve permitir que o usuário e/ou visitante possa selecionar os adicionais do prato que o restaurante oferece ao pedido

### 26.2 Ator Principal
Usuários/Visitantes

### 26.3 Pré-condições
- Acesso à internet
- selecionar prato 

### 26.4 Pós-condições
-  visualizar prato com adicionais no carrinho  

### 26.5 Fluxo de Eventos
#### 26.5.1 Fluxo principal
<ol>
<li> O usuário/visitante abre o aplicativo.</li>
<li> O Usuário/visitante seleciona o restaurante da lista.</li>
<li> O usuário/visitante seleciona o prato.</li>
<li> O restaurante exibe os adicionais que são oferecidos.[FE01]</li>
<li> O usuário/visitante seleciona os adicionais oferecidos pelo restaurante.</li>
</ol>

#### 26.5.2 Fluxo de Exceção FE01: O restaurante não oferece adicionais.
<ol>
<li> O aplicativo mostra o resumo do pedido sem os adicionais.</li>
</ol>
<br />

## 27 UC27 - Alterar Dados pessoais
[Voltar ao índice](#Índice)

### 27.1 Descrição
O aplicativo oferece a possibilidade de o usuário poder alterar seus dados cadastrais.

### 27.2 Ator Principal
Usuários

### 27.3 Pré-condições
- Acesso à internet
- Cadastro no aplicativo

### 27.4 Pós-condições
-  Dados cadastrais alterados com sucesso 

### 27.5 Fluxo de Eventos
#### 27.5.1 Fluxo principal
<ol>
<li> O usuário abre o aplicativo.</li>
<li> O usuário faz login no aplicativo.[FE01]</li>
<li> O usuário acessa as configurações.</li>
<li> O usuário acessa "editar dados".</li>
<li> O usuário altera seus dados cadastrados.</li>
</ol>

#### 27.5.2 Fluxo de Exceção FE01: Usuário não possui cadastro.
<ol>
<li> O aplicativo retorna uma mensagem de erro.</li>
<li> O aplicativo retorna a página anterior.</li>
</ol>
<br />

## 28 UC28 - Visualizar histórico de endereços
[Voltar ao índice](#Índice)

### 28.1 Descrição
O aplicativo deve disponibilizar uma lista com todos os endereços que já foram cadastrados do usuário

### 28.2 Ator Principal
Usuários

### 28.3 Pré-condições
- Acesso à internet
- Possuir cadastro no aplicativo

### 28.4 Pós-condições
-  Lista dos endereços já cadastrados 

### 28.5 Fluxo de Eventos
#### 24.5.1 Fluxo principal
<ol>
<li> O usuário abre o aplicativo.</li>
<li> O usuário faz login no aplicativo.</li>
<li> O usuário seleciona "trocar" no endereço cadastrado.</li>
<li> O aplicativo exibe uma lista com endereços cadastrados.</li>
<li> O usuário seleciona um dos endereços exibidos.[FA01][FA02]</li>
</ol>

#### 28.5.2 Fluxo Alternativo FA01: Localização atual.
<ol>
<li> Usuário seleciona para usar a localização atual.</li>
<li> O aplicativo usa o endereço atual do usuário através do gps.</li>
</ol>

#### 28.5.3 Fluxo Alternativo FA02: inserir endereço.
<ol>
<li> Usuário seleciona para inserir um endereço.</li>
<li> O usuário digita o cep que deseja receber o pedido</li>
<li> O usuário digita o número do endereço</li>
</ol>

#### 28.5.4 Fluxo de Exceção FE01: usuário não possui cadastro.
<ol>
<li> O aplicativo retorna uma mensagem de erro.</li>
<li> Usuário retorna a página anterior.</li>
</ol>
<br />

## 29 UC29 - aplicar voucher
[Voltar ao índice](#Índice)

### 29.1 Descrição
O aplicativo deve disponibilizar uma opção para inserir um código oferecido pelo próprio aplicativo anteriormente

### 29.2 Ator Principal
Usuários

### 29.3 Pré-condições
- Acesso à internet
- Possuir cadastro no aplicativo

### 29.4 Pós-condições
-  voucher aplicado em cima do valor do pedido ou do frete 

### 29.5 Fluxo de Eventos
#### 29.5.1 Fluxo principal
<ol>
<li> O usuário abre o aplicativo.</li>
<li> O usuário faz login no aplicativo.</li>
<li> O usuário faz o seu pedido.</li>
<li> O usuário visualiza o resumo do pedido.</li>
<li> O usuário seleciona em escolher forma de pagamento.</li>
<li> O usuário insere o código recebido anteriormente no campo voucher.[FE01]</li>
</ol>


#### 29.5.2 Fluxo de Exceção FE01: código invalido.
<ol>
<li> O aplicativo retorna uma mensagem informando que o código está errado.</li>
<li> Usuário retorna a página de pagamento.</li>
</ol>
<br />

## 30 UC30 - Inserir CPF/CNPJ
[Voltar ao índice](#Índice)

### 30.1 Descrição
O aplicativo deve disponibilizar a opção de inserir o CPF/CNPJ do usuário.

### 30.2 Ator Principal
Usuários

### 30.3 Pré-condições
- Acesso à internet
- Possuir cadastro no aplicativo
- possuir CPF/CNPJ

### 30.4 Pós-condições
-  CPF/CNPJ inserido na nota fiscal do pedido 

### 30.5 Fluxo de Eventos
#### 30.5.1 Fluxo principal
<ol>
<li> O usuário abre o aplicativo.</li>
<li> O usuário faz login no aplicativo.</li>
<li> O usuário seleciona o pedido desejado.</li>
<li> O aplicativo exibe o resumo do pedido.</li>
<li> O usuário seleciona seleciona a opção de escolha de pagamento.</li>
<li> O usuário insere o seu CPF/CNPJ no campo devido.[FA01][FE01]</li>
</ol>

#### 30.5.2 Fluxo Alternativo FA01: cancelar.
<ol>
<li> Usuário seleciona a opção de cancelar a inserção do dado.</li>
<li> O aplicativo retorna a página de pagamento</li>
</ol>

#### 30.5.3 Fluxo de Exceção FE01: CPF/CNPJ inválidos.
<ol>
<li> O aplicativo retorna uma mensagem informando CPF/CNPJ inaválido.</li>
<li> Usuário retorna a página de pagamento.</li>
</ol>
<br />

## 31 UC31 - Visualizar Resumo do pedido
[Voltar ao índice](#Índice)

### 31.1 Descrição
O aplicativo informa no carrinho o resumo do pedido que o usuário está fazendo.

### 31.2 Ator Principal
Usuário/visitante

### 31.3 Pré-condições
- Acesso à internet
- Ter escolhido os pratos

### 31.4 Pós-condições
-  Resumo do pedido mostrado na tela do celular 

### 31.5 Fluxo de Eventos
#### 31.5.1 Fluxo principal
<ol>
<li> O usuário/visitante abre o aplicativo.</li>
<li> O usuário/visitante seleciona o restaurante.</li>
<li> O usuário/visitante seleciona os pratos do restaurante.</li>
<li> Os pratos escolhidos é colocado no carrinho.</li>
<li> O usuário/visitante seleciona o carrinho.</li>
<li> O aplicativo exibe o resumo do pedido.[FA01][FA02]</li>
</ol>

#### 31.5.2 Fluxo Alternativo FA01: Adicionar mais itens.
<ol>
<li> O usuário/visitante seleciona a opção de adicionar mais itens ao carrinho.</li>
<li> O aplicativo retorna a página de pratos do restaurante escolhido</li>
</ol>

#### 31.5.3 Fluxo Alternativo FA02: Aumentar/diminui a quantidade do pedido.
<ol>
<li> Usuário/visitante seleciona o ícone para aumentar ou diminuir a quantidade do pedido.</li>
<li> O quantidade do pedido é alterado.</li>
<li> O preço do pedido é alterado.</li>
</ol>
<br />

## 32 UC32 - Informar a necessidade de troco
[Voltar ao índice](#Índice)

### 32.1 Descrição
O usuário deve inserir o valor total a ser pago para receber o troco correto do entregador.

### 32.2 Ator Principal
Usuários

### 32.3 Pré-condições
- Acesso à internet
- Possuir cadastro no aplicativo

### 32.4 Pós-condições
-  Troco entregue ao usuário pelo entregador. 

### 32.5 Fluxo de Eventos
#### 32.5.1 Fluxo principal
<ol>
<li> O usuário abre o aplicativo.</li>
<li> O usuário faz login no aplicativo.</li>
<li> O usuário seleciona o pedido desejado.</li>
<li> O aplicativo exibe o resumo do pedido.</li>
<li> O usuário seleciona seleciona a opção de escolha da forma de pagamento.</li>
<li> O usuário escolhe dinheiro como forma de pagamento.[FA01]</li>
<li> É perguntado ao usuário se vai ser preciso de troco.[FA02]</li>
<li> O usuário informa o valor que possui e que vai ser entregue ao entregador.[FA03][FE01]</li>
</ol>

#### 32.5.2 Fluxo Alternativo FA01: Outra forma de pagamento.
<ol>
<li> Usuário escolhe outra forma de pagamento.</li>
<li> O usuário insere os dados da nova forma de pagamento</li>
</ol>

#### 32.5.3 Fluxo Alternativo FA02: Não precisa de troco.
<ol>
<li> O usuário seleciona não.</li>
<li> O aplicativo retorna a página de pagamento</li>
</ol>

#### 32.5.4 Fluxo Alternativo FA03: Cancela solicitação.
<ol>
<li> Usuário seleciona a opção de cancelar a inserção do valor.</li>
<li> O aplicativo retorna a página de pagamento</li>
</ol>

#### 32.5.5 Fluxo de Exceção FE01: Valor inválido.
<ol>
<li> O insere um valor inválido.</li>
<li> O aplicativo informa o erro do valor inserido.</li>
</ol>
<br />

## 33 UC33 - Visualizar lista de pratos
[Voltar ao índice](#Índice)

### 33.1 Descrição
O aplicativo deve exibir a lista de todos os pratos dos restaurantes cadastrados.

### 33.2 Ator Principal
Usuários/visitante

### 33.3 Pré-condições
- Acesso à internet

### 33.4 Pós-condições
-  Lista com todos os pratos do restaurante selecionado. 

### 33.5 Fluxo de Eventos
#### 33.5.1 Fluxo principal
<ol>
<li> O usuário/visitante abre o aplicativo.</li>
<li> O usuário/visitante seleciona o restaurante.</li>
<li> O aplicativo exibe a lista dos pratos do restaurante.[FA01][FA02]</li>
</ol>

#### 33.5.2 Fluxo Alternativo FA01: Aba avaliações.
<ol>
<li> Usuário/visitante seleciona a aba de Avaliações do restaurante.</li>
<li> O aplicativo exibe uma lista com as avaliações feitas pelos os usuários do restaurante</li>
</ol>

#### 33.5.3 Fluxo Alternativo FA02: Aba informações.
<ol>
<li> O usuário seleciona a aba informações.</li>
<li> O aplicativo exibe informações do restaurante inseridas pelo próprio restaurante</li>
</ol>
<br />