# Histórico de Versão

|    Data    |  Versão |        Descrição       |        Autores          |
|:----------:|:-------:|:----------------------:|:-----------------------:|
|  17/04/2018  | 0.1 | Abertura do documento | João Vitor  |
|  17/04/2018  | 0.2 | Adicionando as especificações dos casos de uso  | Lucas Gomes  |
|  27/05/2018  | 0.3 | Adicionando a ata de reunião | Paulo Lopes |

---
#### Pré-Rastreabilidade

* [Ata de reunião](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Ata-de-Reuni%C3%A3o:-Especifica%C3%A7%C3%A3o-de-Uso)

---

## Índice

  [UC01 - Cadastrar-se no iFood.](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#1-uc01---cadastrar-se-no-ifood)<br />
  [UC02 - Visualizar o descobrir.](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#2-uc02---visualizar-o-descobrir)<br />
  [UC03 - Visualizar o Menu de Configurações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#3-uc03---visualizar-o-menu-de-configura%C3%A7%C3%B5es)<br />
  [UC04 - Buscar restaurante ou prato](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#4-uc04---buscar-restaurante-ou-prato)<br />
  [UC05 - Configurar outras notificações](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#5-uc05---configurar-outras-notifica%C3%A7%C3%B5es)<br />
  [UC06 - Visualizar avaliações de restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#6-uc06---visualizar-avalia%C3%A7%C3%B5es-de-restaurantes)<br />
  [UC07 - Sugerir restaurante](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#7-uc07---sugerir-restaurante)<br />
 [UC08 - Recomendar restaurante (via lista de restaurantes)](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#8-uc08--recomendar-restaurantevia-lista-de-restaurantes)<br />
  [UC09 - Adicionar restaurante aos favoritos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#9-uc09---adicionar-um-restaurante-aos-favoritos)<br />
  [UC10 - Trocar endereço](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#10-uc10---trocar-endere%C3%A7o)<br />
  [UC11 - Adicionar um prato ao carrinho](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#11-uc11---adicionar-um-prato-ao-carrinho)<br />
  [UC12 - Realizar Pedido](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#12-uc12--realizar-pedido)<br />
  [UC13 - Realizar Pagamento](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#13-uc13---realizar-pagamento)<br />
  [UC14 - Deslogar do aplicativo do iFood](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#14-uc14---deslogar-do-aplicativo-do-ifood)<br />
  [UC15 - Visualizar histórico de pedidos](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Uso---Versão-0.3#15-uc15---visualizar-hist%C3%B3rico-de-pedidos)


## 1. UC01 - Cadastrar-se no iFood
### 1.1 Descrição
Este caso de uso refere-se à criação uma conta pessoal por cada [visitante]().

### 1.2 Ator Principal
Visitante.

### 1.3 Pré-Condições
- Possuir o aplicativo do iFood instalado.
- Conexão estável com a internet.

### 1.4 Pós-Condições
- Criação de conta pessoal por conta do visitante no iFood.

### 1.4 Fluxo de Eventos
#### 1.4.1 Fluxo Principal
<ol>
  <li>Visitante acessa o aplicativo do iFood.</li>
  <li>Visitante clica no menu ícone "Eu".</li>
  <li>Visitante clica em "Entrar ou Cadastrar".</li>
  <li>Visitante clica em "Quero me cadastrar"</li>
  <li>Visitante clica em "Entrar com o Facebook" [FA01][FA02].</li>
  <li>Visitante é redirecionado para o Facebook _caso esteja logado em sua conta do Facebook o visitante já é cadastrado no iFood.</li>
  <li>Visitante realiza login no Facebook.</li>
  <li>Visitante permite o iFood utilizar suas informações do Facebook.</li>
  <li>Visitante é redirecionado para seu perfil.</li>
</ol>

#### 1.4.2 Fluxo Alternativo [FA01] - Entrar com número de celular
<ol>
  <li>Visitante clica no botão "Entrar com o Número do Celular". [FE01]</li>
  <li>Visitante é redirecionado para uma aba onde escolhe o DDI do país e digita o seu número de celular.</li>
  <li>Visitante recebe uma sms no número de celular informado com um código de login.</li>
  <li>Visitante é redirecionado para uma aba no iFood para inserir o código recebido.</li>
  <li>Visitante é redirecionado para o seu perfil.</li>
</ol>

#### 1.4.3 Fluxo Alternativo [FA02] - Entrar com email
<ol>
  <li>Visitante preenche os campos: nome, telefone, email e senha. [FE01]</li>
  <li>Visitante clica em "Criar conta".</li>
  <li>Visitante recebe mensagem de criação de conta no iFood em seu email.</li>
  <li>Visitante é redirecionado para o seu perfil.</li>
</ol>

#### 1.4.4 Fluxo de Excessão [FE01] - Campos preenchidos incorretamente
<ol>
  <li>Visitante preenche os campos de forma incorreta.</li>
  <li>O campo é limpo.</li>
  <li>Volta para os passos 1 do [FA01] ou 2 do [FA02].</li>
</ol>

<br />

## 2. UC02 - Visualizar o Descobrir
### 2.1 Descrição 
Este caso de uso refere-se ao acesso do filtro descobrir pelo [visitante]() ou [usuário]().

### 2.2 Ator
[Visitante]()/[Usuário]()

### 2.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 2.4 Pós-condições
- Visualização da lista sugerida pelo iFood com o filtro descobrir

### 2.5 Fluxo de Eventos
#### 2.5.1 Fluxo Principal 
<ol>
  <li>Visitante acessa o aplicativo do iFood.</li>
  <li>Visitante clica no menu ícone "Descobrir".</li>
  <li>Visitante é redirecionado para lista sugerida pelo iFood com o filtro descobrir[FE01].</li>
</ol>

#### 2.5.2 Fluxo de Exceção [FE01] - Lista sugerida pelo iFood não é mostrada corretamente
<ol>
  <li>Visitante recarrega aplicativo.</li>
  <li>Volta para o passo 2 do fluxo principal.</li>
</ol>

<br />

## 3. UC03 - Visualizar o Menu de Configurações

### 3.1 Descrição 
Este caso de uso refere-se ao acesso do menu de configurações pelo [visitante]() ou [usuário]().

### 3.2 Ator
[Visitante]()/[Usuário]()

### 3.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 3.4 Pós-condições
-  Visualização do menu de configurações pessoais

### 3.5 Fluxo de Eventos
#### 3.5.1 Fluxo Principal 
<ol>
  <li>Visitante ou usuário acessa o aplicativo do iFood.</li>
  <li>Visitante ou usuário clica no ícone "Eu".</li>
  <li>Visitante ou usuário. [FE01]</li>
  <li>Usuário clica no botão "configurações", que possui a forma de uma engrenagem.</li>
  <li>Menu de configurações é acessado com sucesso.</li>
</ol>

#### 3.5.2 Fluxo de Excessão [FE01] - Menu de configurações não é carregado  
<ol>
  <li>Visitante recarrega aplicativo.</li>
  <li>Volta para o passo 2 do fluxo principal.</li>
</ol>

<br />

## 4. UC04 - Buscar restaurante ou prato

### 4.1 Descrição 
 Este caso de uso refere-se a busca de restaurante ou prato pelo [visitante]() ou [usuário]().

### 4.2 Ator
[Visitante]()/[Usuário]()

### 4.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 4.4 Pós-condições
-  Visualização dos restaurantes ou pratos pesquisados

### 4.5 Fluxo de Eventos
#### 4.5.1 Fluxo Principal 
<ol>
  <li>Visitante ou usuário acessa o aplicativo do iFood.</li>
  <li>Visitante ou usuário acessa o campo de pesquisa.</li>
  <li>Visitante ou usuário insere palavras-chave de sua pesquisa. [FA01]</li>
  <li>Visitante ou usuário visualiza o restaurante ou prato resultante ou da pesquisa. [FE01]</li>
</ol>

#### 4.5.2 Fluxo Alternativo [FA01] - O visitante ou usuário desiste da pesquisa
<ol>
  <li>Visitante ou usuário não confirma a pesquisa de restaurante ou prato.</li>
  <li>O restaurante ou prato não é pesquisado.</li>
</ol>

#### 4.5.3 Fluxo de Excessão [FE01] - Prato ou resultante não existente 
<ol>
  <li>Visitante ou usuário recebe mensagem da inexistência do prato ou restaurante.</li>
  <li>Volta para o passo 2 do fluxo principal.</li>
</ol>

<br />

## 5. UC05 - Configurar outras notificações

### 5.1 Descrição 
Este caso de uso refere-se a configuração de outra notificação pelo [usuário]().

### 5.2 Ator
[Usuário]().

### 5.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Possuir conta no iFood

### 5.4 Pós-condições
-  Configurações de outras notificações por parte do usuário

### 5.5 Fluxo de Eventos
#### 5.5.1 Fluxo Principal 
<ol>
  <li>Visitante ou usuário acessa o aplicativo do iFood.</li>
  <li>Visitante ou usuário clica no ícone "Eu"</li>
  <li>Visitante ou usuário. [FE01]</li>
  <li>Usuário clica no botão "configurações", que possui a forma de uma engrenagem.</li>
  <li>Usuário clica em "notificações".</li>
  <li>Usuário ativa ou desativa as "notificações".</li>
</ol>

<br />

## 6. UC06 - Visualizar avaliações de restaurantes

### 6.1 Descrição 
Permite que o usuário e/ou visitante possa visualizar todas as avaliações que já foram feitas.

### 6.2 Ator
[Visitante]()/[Usuário]().

### 6.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Perfil do restaurante existir no aplicativo
- Usuário ou visitante ter visualizado perfil do restaurante

### 6.4 Pós-condições
- Avaliações do restaurante são mostradas na tela

### 6.5 Fluxo de Eventos
#### 6.5.1 Fluxo Principal 
<ol>
  <li>Visitante ou usuário acessa o aplicativo do iFood.</li>
  <li>Usuário e/ou visitante seleciona o restaurante.</li>
  <li>Usuário e/ou visitante acessa a aba de avaliações do restaurante.</li>
  <li>As avaliações feitas são mostradas para o usuário e/ou visitante.</li>
</ol>

#### 6.5.2 Fluxo Alternativo [FA01] - Acessar Carrinho
<ol>
  <li>Visitante ou usuário acessa o aplicativo do iFood.</li>
  <li>Usuário e/ou visitante seleciona o restaurante.</li>
  <li>Usuário e/ou visitante acessa a aba de avaliações do restaurante.</li>
  <li>As avaliações feitas são mostradas para o usuário e/ou visitante.</li>
</ol>

#### 6.5.3 Fluxo Alternativo [FA02] - Voltar para a página anterior 
<ol>
  <li>Usuário e/ou Visitante clica no ícone para voltar à página anterior.</li>
  <li>Usuário e/ou Visitante retorna à página com a lista de restaurantes.</li>
</ol>

<br />

## 7. UC07 - Sugerir restaurante

### 7.1 Descrição 
Permite que o usuário possa sugerir novos restaurantes pré-selecionados pelo aplicativo por meio de votação ou sugerindo um novo restaurante não citado pelo aplicativo.

### 7.2 Ator
[Usuário]().

### 7.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Usuário deve entrar na aba do perfil
- Usuário deve entrar na aba de configurações

### 7.4 Pós-condições
- O aplicativo retorna uma mensagem de confirmação da sugestão

### 7.5 Fluxo de Eventos
#### 7.5.1 Fluxo Principal 
<ol>
  <li>Usuário acessa o aplicativo do iFood.</li>
  <li>Usuário acessa a página de perfil.</li>
  <li>Usuário acessa as configurações.</li>
  <li>Usuário clica em sugerir restaurantes.</li>
  <li>Usuário vota em um restaurante sugerido pelo aplicativo.</li>
  <li>Usuário sugere um novo restaurante informando email, nome do estabelecimento e contato.</li>
</ol>

#### 7.5.2 Fluxo Alternativo [FA01] - Busca restaurante
<ol>
  <li>Usuário busca um restaurante para votar</li>
  <li>Usuário vota no restaurante buscado.</li>
</ol>

#### 7.5.3 Fluxo Alternativo [FA02] - Voltar para a página anterior 
<ol>
  <li>Usuário clica no ícone para voltar à página anterior.</li>
  <li>Usuário retorna à página de configurações.</li>
</ol>

<br />

## 8. UC08 -Recomendar restaurante(via lista de restaurantes)

### 8.1 Descrição 
Permite que o usuário possa sugerir novos restaurantes direto da lista dos restaurantes.

### 8.2 Ator
[Usuário]().

### 8.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Usuário deve estar logado
- Usuário deve entrar na aba de configurações

### 8.4 Pós-condições
- Restaurante é recomendado a ser incluído no iFood

### 8.5 Fluxo de Eventos
#### 8.5.1 Fluxo Principal 
<ol>
  <li>Usuário acessa o aplicativo do iFood.</li>
  <li>Usuário visualiza a lista de restaurantes.</li>
  <li>Usuário clica em sugerir restaurantes.</li>
  <li>Usuário vota em um restaurante sugerido pelo aplicativo.</li>
  <li>Usuário sugere um novo restaurante.</li>
</ol>

#### 8.5.2 Fluxo Alternativo [FA01] - Inserir localização manualmente
<ol>
  <li>Usuário busca um restaurante para votar</li>
  <li>Usuário vota no restaurante buscado.</li>
</ol>

#### 8.5.3 Fluxo Alternativo [FA02] - Voltar para a página anterior 
<ol>
  <li>Usuário clica no ícone para voltar à página anterior.</li>
  <li>Usuário retorna à página de configurações.</li>
</ol>

<br />

## 9. UC09 - Adicionar um restaurante aos favoritos

### 9.1 Descrição 
Permite que o usuário adicione um restaurante à sua lista de favoritos.

### 9.2 Ator
[Usuário]().

### 9.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Usuário deve possuir cadastro
- Usuário deve estar logado
- Usuário deve estar na página do restaurante que deseja favoritar

### 9.4 Pós-condições
- Restaurante adicionado à lista de favoritos

### 9.5 Fluxo de Eventos
#### 9.5.1 Fluxo Principal 
<ol>
  <li>Usuário acessa o aplicativo do iFood.</li>
  <li>Usuário busca o restaurante desejado.</li>
  <li>Usuário acessa a página do restaurante que deseja favoritar.</li>
  <li>Usuário clica no botão "Favoritar restaurante", que possui a forma de um coração.</li>
  <li>Restaurante é adicionado à lista de favoritos do usuário.</li>
</ol>

#### 9.5.2 Fluxo Alternativo [FA01] - Selecionar restaurante na lista
<ol>
  <li>Usuário visualiza a lista de restaurantes próximos.</li>
  <li>Usuário acessa a página do restaurante que deseja favoritar.</li>
  <li>Usuário clica no botão "Favoritar restaurante", que possui a forma de um coração.</li>
  <li>Restaurante é adicionado à lista de favoritos do usuário.</li>
</ol>

<br />

## 10. UC10 - Trocar endereço

### 10.1 Descrição 
Este caso de uso refere-se à trocar a localização atual do [visitante]() ou [usuário]().

### 10.2 Ator
[Visitante]()/[Usuário]().

### 10.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 10.4 Pós-condições
- Sistema respondendo coerentemente com a localização inserida.

### 10.5 Fluxo de Eventos
#### 10.5.1 Fluxo Principal 
<ol>
  <li>Visitante ou Usuário acessa o aplicativo do iFood.</li>
  <li>Visitante ou Usuário clica no ícone "TROCAR".</li>
  <li>Visitante ou Usuário seleciona a opção “Usar minha localização”.</li>
  <li>Localização é trocada usando GPS do aparelho.</li>
</ol>

#### 10.5.2 Fluxo Alternativo [FA01] - Inserir endereço manualmente
<ol>
  <li>Visitante ou Usuário seleciona a opção "Inserir endereço".</li>
  <li>Visitante ou Usuário coloca seu CEP para ajudar, ou vai diretamente preencher os campos: estado, cidade, endereço, número.</li>
  <li>Visitante ou Usuário seleciona o endereço sugerido pelo aplicativo.</li>
  <li>Localização é trocada.</li>
</ol>

#### 10.5.3 Fluxo Alternativo [FA02] - Utilizar últimos endereços utilizados
<ol>
  <li>Visitante ou Usuário seleciona dentre os endereços listados na tabela “Últimos endereços usados”.</li>
  <li>Localização é trocada.</li>
</ol>

<br />

## 11. UC11 - Adicionar um prato ao carrinho

### 11.1 Descrição 
Após a escolha do [prato]() desejado o [usuário]()/[visitante]() envia-o para o [carrinho]().

### 11.2 Ator
[Visitante]()/[Usuário]().

### 11.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet

### 11.4 Pós-condições
- Adição dos [pratos]() no [carrinho]().

### 11.5 Fluxo de Eventos
#### 11.5.1 Fluxo Principal 
<ol>
  <li>Visitante ou Usuário acessa o aplicativo do iFood.</li>
  <li>Visitante ou Usuário visualiza a lista de restaurantes.</li>
  <li>Visitante ou Usuário seleciona um restaurante desejado.</li>
  <li>Visitante ou Usuário visualiza o cardápio do restaurante.</li>
  <li>Visitante ou Usuário seleciona prato desejado.</li>
  <li>Visitante ou Usuário adiciona os adicionais.</li>
  <li>Visitante ou Usuário visualiza o prato e o valor total.</li>
  <li>Visitante ou Usuário seleciona o botão “adicionar ao carrinho”.</li>
  <li>Visitante ou Usuário é encaminhado para a página do carrinho.</li>
  <li>Visitante ou Usuário visualiza todos os pratos escolhidos.</li>
  <li>Visitante ou Usuário visualiza o valor total com a taxa de entrega.</li>
</ol>

#### 11.5.2 Fluxo Alternativo [FA01] - Adicionar mais itens ao carrinho
<ol>
  <li>Visitante ou Usuário após já terem escolhido o primeiro prato, clica no botão “Adicionar mais itens”.</li>
  <li>Visitante ou Usuário seleciona outro restaurante ou prato.</li>
  <li>Visitante ou Usuário adiciona os adicionais.</li>
  <li>Visitante ou Usuário visualiza o prato e o valor total.</li>
  <li>Visitante ou Usuário seleciona o botão “adicionar ao carrinho”.</li>
  <li>Visitante ou Usuário visualiza todos os pratos escolhidos.</li>
  <li>Visitante ou Usuário visualiza o valor total com a taxa de entrega.</li>
</ol>

#### 11.5.3 Fluxo Alternativo [FA02] - Altera quantidade dos pratos
<ol>
  <li>Visitante ou Usuário enviar o prato desejado ao carrinho.</li>
  <li>Visitante ou Usuário seleciona o botão de “+”, para adicionar mais um prato do mesmo, ou clica no botão de “-”, para retirar o prato.</li>
  <li>O valor total dos pratos é alterado automaticamente.</li>
</ol>

<br />

## 12. UC12- Realizar Pedido

### 12.1 Descrição 
Concluir as etapas de escolha de restaurante e de pratos com seus adicionais, assim como o realizar pagamento.

### 12.2 Ator
[Usuário]().

### 12.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Usuário estar logado no sistema.
- Adicionar prato ao carrinho 
- Usuário deve entrar na aba de configurações.

### 12.4 Pós-condições
- Entrega do prato pedido realizada pelo entregador.

### 12.5 Fluxo de Eventos
#### 12.5.1 Fluxo Principal 
<ol>
  <li>Usuário seleciona o prato.</li>
  <li>Usuário adiciona o prato ao carrinho.</li>
  <li>Usuário escolhe a forma de pagamento.</li>
  <li>Usuário finaliza o pagamento.</li>
</ol>

#### 12.5.2 Fluxo de Exceção [FE01] - Restaurante fechado
<ol>
  <li>Usuário escolhe o restaurante fora do horário de funcionamento.</li>
  <li>O aplicativo avisa ao usuário que o restaurante está fora do horário de funcionamento.</li>
</ol>

<br />

## 13. UC13 - Realizar Pagamento

### 13.1 Descrição 
O usuário realiza o pagamento dos pratos que estão no carrinho.

### 13.2 Ator
[Usuário]().

### 13.3 Pré-condições
- Possuir o aplicativo do iFood instalado
- Conexão estável com a internet
- Usuário estar logado no sistema.
- Possuir pratos no carrinho.

### 13.4 Pós-condições
- Pagamento ter sido realizado com sucesso.

### 13.5 Fluxo de Eventos
#### 13.5.1 Fluxo Principal 
<ol>
  <li>Usuário escolhe a forma de pagamento.</li>
  <li>Usuário insere os dados necessários da forma escolhida para o pagamento.</li>
  <li>O pagamento é processado.</li>
  <li>O aplicativo informa a aceitação da forma de pagamento.</li>
</ol>

#### 13.5.2 Fluxo Alternativo [FA01] - Cancelar o pedido
<ol>
  <li>Usuário desiste do pagamento do pedido.</li>
  <li>Usuário remove os pedidos do carrinho.</li>
</ol>

#### 13.5.2 Fluxo de Exceção [FE01] - Pagamento não autorizado
<ol>
  <li>O aplicativo retorna uma mensagem para escolha de outra forma de pagamento.</li>
  <li>Usuário retorna à página anterior para escolha de outra forma de pagamento.</li>
</ol>

<br />
<br />

## 14. UC14 - Deslogar do aplicativo do iFood

### 14.1 Descrição
Esse caso de uso se refere ao encerramento da sessão do usuário no aplicativo do iFood.

### 14.2 Ator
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
  <li>Usuário acessa o menu de configurações, clicando em sua foto ou avatar.</li>
  <li>Usuário seleciona a aba "configurações".</li>
  <li>Usuário clica em "sair".</li>
  <li>O aplicativo redireciona o usuário para o menu de configurações com a sessão encerrada.</li>
</ol>

#### 14.5.2 Fluxo Alternativo [FA01] - Cancelar o encerramento de sessão
<ol>
  <li>Usuário desiste de encerrar a sessão.</li>
  <li>Usuário continua logado no aplicativo.</li>
</ol>

#### 14.5.2 Fluxo de Exceção [FE01] - Falta de conexão com internet
<ol>
  <li>O aplicativo retorna uma mensagem de erro.</li>
  <li>Usuário tem sua sessão encerrada pelo aplicativo.</li>
</ol>

<br />
<br />

## 15. UC15 - Visualizar histórico de pedidos

### 15.1 Descrição
Esse caso de uso se refere ao encerramento da sessão do usuário no aplicativo do iFood.

### 15.2 Ator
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
  <li>Usuário acessa o menu de configurações, clicando em sua foto ou avatar.</li>
  <li>Usuário seleciona a aba "pedidos".</li>
  <li>O aplicativo redireciona o usuário para uma página com todos os seus pedidos.</li>
</ol>

#### 15.5.2 Fluxo Alternativo [FA01] - Usuário não possui nenhum pedido realizado
<ol>
  <li>Usuário acessa o histórico de pedidos.</li>
  <li>Aplicativo envia mensagem informando que o usuário não possui pedidos.</li>
</ol>

<br />
<br />
