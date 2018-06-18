# Documento de arquitetura

## Histórico de Revisão

|    Data    | Versão | Descrição | Autor |
|:----------:|:------:|:---------:|:-----:|
| 16/04/2018 | 1.0    |  Primeira versão estável | Carlos Aragon, Wallacy Braz, Bruno Matias, Daniel Marques |
<br>

[1. Introdução](#:introdução)<br>
[2. Representação da Arquitetura](#:representaçã:d:arquitetura)<br>
[3. Metas e Restrições de Arquitetura](#:meta:restriçõe:d:arquitetura)<br>
[4. Visão de Casos de Uso](#:visã:d:caso:d:uso)<br>
[5. Visão Lógica](#:visã:lógica)<br>
[6. Visão de Implementação](#:visã:d:implementação)<br>
[7. Tamanho e Desempenho](#:tamanh:desempenho)<br>
[8. Qualidade](#:qualidade)<br>

## 1. Introdução

## 1.1   Finalidade

Este documento utiliza uma série de percepções arquiteturais diferentes para ilustrar aspectos do sistema e com isso apresentar uma visão geral da arquitetura. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

## 1.2   Escopo

### 2. Representação da Arquitetura

O presente documento limita-se a fornecer uma visão estrutural segundo a arquitetura que será utilizada pelo sistema. Nele, poderão ser visualizados os seguintes tipos de visões estruturais: A visão de caso de Uso, de Lógica, de Processo, de Implantação e, finalmente, de Implementação.  Além disso, buscará descrever as camadas segundo sua contextualização dentro da estrutura arquitetural.

<p align="justify">A  arquitetura utilizada será a Representational State Transfer (REST), própria para APIs Web, em conjunto com MVT, arquitetura nativa do Django. O REST é um padrão arquitetural que baseado em uma série de princípios que definem como recursos web são definidos e endereçados. Por isso é uma alternativa a SOAP e ao JavaScript Object Notation (JSON). 

<br>**A arquitetura REST é caracterizada por:**<br>
<br>Estado e funcionalidades são divididos em recursos distribuídos.<br>
<br>Todos os recursos são endereçados de forma única usando um grupo mínimo e uniforme de comandos(tipicamente comandos HTTP de GET, POST, PUT ou DELETE).<br>
<br>O protocolo é cliente/servidor, stateless, uniforme e com suporte para cache.<br>

<img src="https://github.com/CodeCollegeGroup/django-rest-denunciation/wiki/images/rest_messages.jpg" width=800></img>
<center> <strong>Imagem 1: </strong> Diagrama do funcionamento REST</center>

<p align="justify">A  arquitetura MTV, própria do Django e aderente ao MVC. De acordo com o Django Book, segue o padrão MVC suficientemente para ser considerado um framework MVC.
	<br><br>Funcionamento do MTV:<br><br>
O MTV separa o projeto estruturalmente em três partes:<br>
<br>Model<br>Template<br>View  

<img src="https://github.com/CodeCollegeGroup/django-rest-denunciation/wiki/images/image1.png" width=800></img>
<center> <strong>Imagem 1: </strong> Diagrama do funcionamento do MTV </center>

#### 2.1 Model

<p align="justify">As models do MVC e do MTV possuem responsabilidades equivalentes. Cada classe da Model se compara a uma tabela do banco de dados, enquanto as instâncias dessas classes, representam os registros dessas tabelas. Para adicionar valores ao banco, é necessário apenas defin:los nas variáveis correspondentes. Nesta camada se encontram especificações a respeito dos dados (como validar, acessar, comportamentos e as relações entre os dados).

#### 2.2 View

<p align="justify">Tendo como base a documentação do Django, a view descreve os dados que serão apresentados ao usuário. Não necessariamente a aparência dos dados, mas quais dados serão apresentados. A view descreve os dados que você (usuário) vê, não como você vê.
Dessa forma, no Django, uma "view" é a  função de callback do Python (retorno de chamada para uma URL em particular), que descreve quais dados serão apresentados (despache/renderização dos displays). Além de ser a camada que aplica as regras de negócios. Enfim, toda parte de controle.

### 3. Metas e Restrições de Arquitetura

### Segurança
 A API deverá prezar pela segurança dos dados da aplicação integrada, garantindo assim que não existem brechas de segurança conhecidas.

### Ferramentas de Desenvolvimento
A linguagem utilizada na aplicação é o Python (versão 3) com a utilização do framework Django (versão  2.0.4).<br>Para o ambiente de desenvolvimento é utilizado a ferramenta Docker.

### Confiabilidade
A confiabilidade é assegurada pela cobertura de teste, mínima, de 80%.

### 5. Visão Lógica

<p align="justify">O sistema utiliza a base da arquitetura MTV e REST, em que a site se adapta ao browser do usuário, ou seja, todos os tipos de usuários podem acessar os dados a partir do navegador. Os três  tipos de usuários, quando realizarem acesso ao site, terão contato com a view, que realizará uma requisição, executando as ações lógicas.

#### 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

<img src="https://github.com/CodeCollegeGroup/CodeCollege/wiki/images/image2.jpg" ></img>
<center><strong>Imagem 4: </strong> Arquitetura MVT do Django </center>


### 6. Visão de Implementação

#### 6.1 Diagrama de Pacotes (V0)

<img src="https://github.com/CodeCollegeGroup/CodeCollege/wiki/images/package_diagram.jpg" />

#### 6.2 Diagrama de Classe (V1.1)

<img src="https://github.com/CodeCollegeGroup/CodeCollege/wiki/images/DiagramaDeClasse-1.1.png" />

### 7. Tamanho e Desempenho

<p align="justify">Por se tratar de uma plataforma web em que os objetivos principais são servir para a divulgação de projetos produzidos em universidades e que inicialmente não está prevista uma grande quantidade de acessos e nem processamento de um grande volume de dados, não será necessário ser muito exigente com relação ao hardware para a hospedagem da plataforma.
Com relação ao acesso, a arquitetura foi escolhida de forma que o sistema tenha mecanismos de armazenamento, navegação, busca e modificação de publicações de projetos eficientes.

### 8. Qualidade

<p align="justify">O uso da arquitetura MTV, que é necessária devido à utilização do framework Django, propõe uma maneira de organização das camadas da aplicação que as tornam mais independentes e torna o código mais compreensível e manutenível. Além de que é uma arquitetura com uma grande comunidade por trás dela tornando fácil a manutenção da aplicação, por ser algo bastante difundida e utilizada.

