### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|17/04/2018|   0.1    | Abertura de documento  |  Bruno Dantas  |
|17/04/2018|   0.2    | Elaboração das especificações | Martha Dantas        |
|28/05/2018|   0.3    | Adição da ata de reunião | Paulo Lopes |
|09/06/2018|   0.4    | Atualizando desempenho e suportabilidade | Paulo Lopes |
|09/06/2018|   1.0    | Criação tópico requisitos específicos ao iFood | João Vitor |

---
#### Pré-Rastreabilidade

* [Ata de reunião](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Ata-de-Reunião:-Especificação-Suplementar)

---

## Sumário

1. [Introdução](#1)
   - 1.1 [Finalidade](#1_1)
   - 1.2 [Escopo](#1_2)
   - 1.3 [Definições, Acrônimos e Abreviações](#1_3)
   - 1.4 [Referências](#1_4)
2. [Funcionalidades](#2)
3. [Usabilidade](#3)
   - 3.1 [Requisito de Usabilidade Um](#3_1)
4. [Confiabilidade](#4)
5. [Desempenho](#5)
6. [Suportabilidade](#6)
7. [Restrições de Design](#7)
8. [Interfaces](#8)
   - 8.1 [Interfaces do Usuário](#8_1)
   - 8.2 [Interfaces de Hardware](#8_2)
   - 8.3 [Interfaces de Software](#8_3)
   - 8.4 [Interfaces de Comunicação](#8_4)
9. [Observações  Legais, de Copyright e Outros](#9)

___

## 1. <a name="1">Introdução</a>
Este documento captura os requisitos de qualidade relacionados ao [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) IFOOD que não foram contemplados nas Especificação de Casos de Uso.


### <a name="1_1">1.1 Finalidade</a>

A finalidade deste documento é definir os requisitos de qualidade para o [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo). Em conjunto com as  Especificação de Casos de Uso essas especificações possuem um conjunto mais completo de requisitos do [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).

### <a name="1_2">1.2 Escopo</a>

Este artefato documenta  as especificações relacionadas ao [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo), que objetiva, principalmente, facilitar e agilizar a comunicação entre usuários e [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) que oferecem entregas em domicílio.

### 1.3 <a name="1_3">Definições, Acrônimos e Abreviações</a>

- Artefato - é um dos vários tipos de subprodutos concretos produzido durante o desenvolvimento de software;

### <a name="1_4">1.4 Referências</a>

Projeto de Software Floricultura Beija-Flor. Especificação  Suplementar do PHP	Software Company. Disponível em:
[Especificação Suplementar Exemplo](https://aprender.ead.unb.br/pluginfile.php/409518/mod_resource/content/1/Especificacao_Suplementar_Exemplo.pdf). Acesso em: 17 de Abril de 2018.

RODRIGUES, Natália; BORGES,	Felipe; NOBREGA, Mateus; da SILVA Guilherme. Especificação Suplementar. Disponível em:
[Receita-Mais](https://github.com/fga-gpp-mds/2017.2-Receita-Mais/wiki/Especifica%C3%A7%C3%A3o-Suplementar). Acesso em: 17 de Abril de 2018.


## 2. <a name="2">Funcionalidade</a>

Os requisitos funcionais são capturados através das Especificação de Casos de Uso e estão, assim como os requisitos não funcionais especificados e listados, no artefato [Moscow](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Prioriza%C3%A7%C3%A3o-de-requisitos---Moscow#requisitos-n%C3%A3o-funcionais).


## 3. <a name="3">Usabilidade</a>
* Facilidade de uso.
* Design intuitivo, com ícones de fácil interpretação pelo usuário.
* Informar ao usuário quando uma ação é ou não permitida.
* Funcionalidades críticas devem ser simples e rápidas de serem feitas.

### 3.1  <a name="3_1"> Requisito de Usabilidade Um</a>

O usuário deve possuir conhecimento prévios sobre como utilizar Smartphone.


## 4. <a name="4">Confiabilidade</a>

 * O [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) deverá garantir a privacidade dos dados bancário e pessoais de seus usuários.
 * O [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) não pode permitir que os dados armazenados sejam acessados por terceiros.
 * Falhas deve ser minimizado ao máximo pelo [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo), visando o menor dano aos usuários.
 * O [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) não deve informar dados equivocados aos usuários.
 * O [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) deve está disponível 24 horas por dia, 7 dias na semana.

## 5. <a name="5">Desempenho</a>
* O tempo de resposta  do [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) deve ser mínimo possível.
* O [aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) deve ser otimizado para gastar o mínimo de dados móveis possível.
* O [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) deve suportar múltiplos acessos simultâneos.
* A Atualização de status deve ter tempo máximo de 1 segundo.

## 6. <a name="6">Suportabilidade</a>
O [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) deve funcionar nos seguintes sistemas operacionais e seus respectivos módulos, como por exemplo a localização, essencial para identificar a localização do usuário mais facilmente:
* Android.
* IOS 9.0 ou superior.
* Windows phone 8.


## <a name="7">7. Restrições de Design</a>

O [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) deve ser responsivo, ou seja,  ajustável a diferentes resoluções e tamanho de tela.


## 8. <a name="8">Interfaces</a>

Esta seção define as interfaces que devem ser suportadas pelo [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo).


### 8.1  <a name="8_1">Interface do Usuário</a>
* Lista de [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)
* Descobrir Promoções e [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)
* Filtros Personalizados
* Busca de [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)
* Login de Usuário 
* Cadastro de Usuário
* Configurações de Perfil de Usuário
* Adicionar prato ao Carrinho
* Efetuar Pedido
* Efetuar Pagamento 
* Status de Pedido Realizado
* Perfil de [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante)

### 8.2  <a name="8_2">Interface de Hardware</a>
* Smarthphones
* Tablets e Ipads

### 8.3  <a name="8_3">Interface de Software</a>
* Android
* IOS
* Windows Phone

### 8.4  <a name="8_4">Interface de Comunicação</a>
* Wi-Fi
* Internet Móvel


## 9. <a name="9">Observações Legais, de Copyright e Outros</a>

Os [restaurantes](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#restaurante) que disponibilizam seus serviços no [Aplicativo](https://github.com/Requisitos-2018-1-iFood/iFood/wiki/Modelagem:-L%C3%A9xico#aplicativo) estão sujeitos a legislação do Cadastro Nacional da Pessoa Jurídica(CNPJ).

## 10. <a name="10">Requisitos não funcionais específicos ao iFood</a>
* Baixo tempo de entrega:<br/>
O sistema deve ser responsável por minimizar o tempo entre a solicitação do usuário e a comunicação ao restaurante para um baixo tempo de entrega.
* Maiores lucros:<br/>
O sistema deve ser desenvolvido de forma que os lucros do iFood possuam crescimento.
* Alta adesão de clientes e restaurantes:<br/>
O sistema deve ser desenvolvido para possuir alta adesão de clientes e restaurantes.
* Rápida comunicação entre iFood e restaurante:<br/>
O sistema deve ser desenvolvido para a comunicação entre o iFood e restaurante ser a mais rápida possível.
* Integração do sistema de entregas do restaurante com o iFood:<br/>
O sistema deve ser desenvolvido para haver integração entre o sistema de entregas do restaurante e o iFood
* Maior divulgação do iFood:<br/>
O sistema deve possuir ferramentas que facilitem a sua divulgação em meios de comunicação.
* Praticidade ao fazer um pedido:<br/>
O sistema deve possuir uma maneira de realizar pedidos prática e intuitiva.
* Boa reputação dos restaurantes presentes no aplicativo iFood:<br/>
O sistema deve apenas possuir restaurantes com boa reputação.
* Bons Critérios de qualidade para ingresso de restaurante ao iFood:<br/>
O sistema deve possuir critérios de qualidade para ingresso de novo restaurante.
* Maior custo benefício:<br/>
O sistema deve oferecer um maior custo benefício ao cliente do que ao usar aplicativos concorrentes.