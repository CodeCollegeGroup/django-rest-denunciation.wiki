# Documento de arquitetura

## Histórico de Revisão

|    Data    | Versão | Descrição | Autor |
|:----------:|:------:|:---------:|:-----:|
| 16/04/2018 | 1.0    |  Primeira versão estável | Carlos Aragon, Wallacy Braz, Bruno Matias, Daniel Marques |
<br>

[1. Introdução](#:introdução)<br>
[2. Representação da Arquitetura](#:representaçã:d:arquitetura)<br>
[3. Metas e Restrições de Arquitetura](#:meta:restriçõe:d:arquitetura)<
[4. Visão Lógica](#:visã:lógica)<br>
[5. Visão de Implementação](#:visã:d:implementação)<br>

## 1. Introdução

## 1.1   Finalidade

Este documento utiliza uma série de percepções arquiteturais diferentes para ilustrar aspectos do sistema e com isso apresentar uma visão geral da arquitetura. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

## 2   Escopo

### 2.1 Representação da Arquitetura

O presente documento limita-se a fornecer uma visão estrutural segundo a arquitetura que será utilizada pelo sistema. Nele, poderão ser visualizados os seguintes tipos de visões estruturais: A visão de Lógica, de Processo, de Implantação e, finalmente, de Implementação.  Além disso, buscará descrever as camadas segundo sua contextualização dentro da estrutura arquitetural.

<p align="justify">O projeto se utilizara do framework Django REST, ferramenta propria para a criação de APIs Web, esse framework se utiiza de uma mescla da arquitetura REST em conjunto com o MT, do MTV nativo do Django. O REST é um padrão arquitetural que baseado em uma série de princípios que definem como recursos web são definidos e endereçados. Ja o MTV é uma adaptação do MVC para o Django. 

### 2.2 Arquitetura REST
<br>Estado e funcionalidades são divididos em recursos distribuídos.<br>
<br>Todos os recursos são endereçados de forma única usando um grupo mínimo e uniforme de comandos(tipicamente comandos HTTP de GET, POST, PUT ou DELETE).<br>
<br>O protocolo é cliente/servidor, stateless, uniforme e com suporte para cache.<br>

<img src="https://github.com/CodeCollegeGroup/django-rest-denunciation/wiki/images/rest_messages.jpg" width=800></img>
<center> <strong>Imagem 1: </strong> Diagrama do funcionamento REST</center>

### 2.3 Arquitetura MTV
O MTV separa o projeto estruturalmente em três partes:<br>
<br>Model<br>Template<br>View  

<img src="https://github.com/CodeCollegeGroup/django-rest-denunciation/wiki/images/image1.png" width=800></img>
<center> <strong>Imagem 1: </strong> Diagrama do funcionamento do MTV </center>

#### Model

<p align="justify">As models do MVC e do MTV possuem responsabilidades equivalentes. Cada classe da Model se compara a uma tabela do banco de dados, enquanto as instâncias dessas classes, representam os registros dessas tabelas. Para adicionar valores ao banco, é necessário apenas defin:los nas variáveis correspondentes. Nesta camada se encontram especificações a respeito dos dados (como validar, acessar, comportamentos e as relações entre os dados).

#### View

<p align="justify">Tendo como base a documentação do Django, a view descreve os dados que serão apresentados ao usuário. Não necessariamente a aparência dos dados, mas quais dados serão apresentados. A view descreve os dados que você (usuário) vê, não como você vê.
Dessa forma, no Django, uma "view" é a  função de callback do Python (retorno de chamada para uma URL em particular), que descreve quais dados serão apresentados (despache/renderização dos displays). Além de ser a camada que aplica as regras de negócios. Enfim, toda parte de controle.

#### Template

<p align="justify">O template é um arquivo HTML mesclado com Django Template Language (Linguagem de Template do Django:  DTL). Essa camada tem como função retornar para o usuário a interface visual do programa, que poderá conter também linguagens focadas na apresentação do site para o usuário (javascript, css e afins).


### 3. Metas e Restrições de Arquitetura

#### Segurança
 A API deverá prezar pela segurança dos dados da aplicação integrada, garantindo assim que não existem brechas de segurança conhecidas.

#### Ferramentas de Desenvolvimento
A linguagem utilizada na aplicação é o Python (versão 3) com a utilização do framework Django (versão  2.0.4).<br>Para o ambiente de desenvolvimento é utilizado a ferramenta Docker.

#### Confiabilidade
A confiabilidade é assegurada pela cobertura de teste, mínima, de 80%.

### 4. Visão Lógica

<p align="justify">O sistema utiliza a base da arquitetura MTV e REST, para criar um ambiente propicio ao desenvolvimento de APIs.

#### 4.1 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

<img src="https://github.com/CodeCollegeGroup/django-rest-denunciation/wiki/images/image2.jpg" ></img>
<center><strong>Imagem 4: </strong> Arquitetura MVT do Django </center>


### 5 Visão de Implementação

#### 5.1 Diagrama de Classe (V1.1)

<img src="https://github.com/CodeCollegeGroup/django-rest-denunciation/wiki/images/DiagramaDeClasses-20.jpg" />

#### 5.2 Padrões de Projeto

##### Decorator
O padrão Decorator foi utilizado na forma do decorator do rest framework para que pudessem se utilizar api views básicos e mais incrementados
 
##### State
O padrão State foi aplicado na definição dos estados relativos a cada denúncia, pois entende-se que o fluxo padrão de estados desses objetos não se altera, e sim transita.

##### Singleton
O padrão Singleton foi aplicado nas models referentes aos estados de denúncia, para que não ocorresse o instanciamento de vários objetos diferentes para categorias de denuncia de um mesmo tipo.


