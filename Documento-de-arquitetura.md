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

<p align="justify">A  arquitetura utilizada será a Representational State Transfer (REST), própria para APIs Web. É um padrão arquitetural que baseado em uma série de princípios que definem como recursos web são definidos e endereçados. Por isso o REST é uma alternativa a SOAP e ao JavaScript Object Notation (JSON). 

<br>**Uma aplicação REST é caracterizada por:**<br>
<br>Estado e funcionalidades são divididos em recursos distribuídos.<br>
<br>Todos os recursos são endereçados de forma única usando um grupo mínimo e uniforme de comandos(tipicamente comandos HTTP de GET, POST, PUT ou DELETE).<br>
<br>O protocolo é cliente/servidor, stateless, uniforme e com suporte para cache.<br>

<img src="https://github.com/CodeCollegeGroup/django-rest-denunciation/wiki/images/rest_messages.jpg" width=800></img>
<center> <strong>Imagem 1: </strong> Diagrama do funcionamento REST</center>

#### 2.1 Model

<p align="justify">As models do MVC e do MTV possuem responsabilidades equivalentes. Cada classe da Model se compara a uma tabela do banco de dados, enquanto as instâncias dessas classes, representam os registros dessas tabelas. Para adicionar valores ao banco, é necessário apenas defin:los nas variáveis correspondentes. Nesta camada se encontram especificações a respeito dos dados (como validar, acessar, comportamentos e as relações entre os dados).

#### 2.2 View

<p align="justify">Tendo como base a documentação do Django, a view descreve os dados que serão apresentados ao usuário. Não necessariamente a aparência dos dados, mas quais dados serão apresentados. A view descreve os dados que você (usuário) vê, não como você vê.
Dessa forma, no Django, uma "view" é a  função de callback do Python (retorno de chamada para uma URL em particular), que descreve quais dados serão apresentados (despache/renderização dos displays). Além de ser a camada que aplica as regras de negócios. Enfim, toda parte de controle.

#### 2.3 Template

<p align="justify">O template é um arquivo HTML mesclado com Django Template Language (Linguagem de Template do Django:  DTL). Essa camada tem como função retornar para o usuário a interface visual do programa, que poderá conter também linguagens focadas na apresentação do site para o usuário (javascript, css e afins).

### 3. Metas e Restrições de Arquitetura

### Suportabilidade
O sistema será suportado pelos principais navegadores web, tais como Mozilla Firefox, Google Chrome,Opera e Microsoft Edge, nas suas versões devidamente atualizadas.

### Usabilidade
A usabilidade do software será garantida por meio de testes feitos utilizando protótipos de alta e baixa fidelidade.

### Ferramentas de Desenvolvimento
A linguagem utilizada na aplicação é o Python (versão 3) com a utilização do framework Django (versão  2.0.4).<br> É utilizado para o fron-end da aplicação a biblioteca React.js, de java script.<br> Para o ambiente de desenvolvimento é utilizado a ferramenta Docker.

### Confiabilidade
A confiabilidade é assegurada pela cobertura de teste, mínima, de 90%.

## 4. Visão de Casos de Uso

### 4.1 Atores

### 4.1.1 Usuário

O usuário se caracteriza por uma individuo que possui um cadastro e está logado no sistema, alem de ter acesso a várias outras micro funcionalidades ele pode principalmente publicar projetos de sua própria autoria.

### 4.1.2 Administrador

O administrador possui acesso as funcionalidades inerentes do usuário, porem foca em gerenciar outros usuários
e moderar comentários e publicações de projetos.

### 4.1.3 Visitante

O visitante se caracteriza pelo individuo que não possui cadastro e somente tem permissão para acessar a funcionalidades básicas do sistema como visualizar um projeto publicado.


### 4.2   Diagrama de caso de uso

<img src="https://github.com/CodeCollegeGroup/CodeCollege/wiki/images/UseCase_Diagram2.png" width=800></img>

| Caso de Uso | Descrição |
|:----:|---------|
| [UC01: Fazer cadastro](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC01) | O visitante se cadastra |
| [UC02: Fazer login](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC02) | O usuário efetua o login |
| [UC03: Deslogar](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC03) | O usuário desloga |
| [UC04: Publicar projeto](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC04) | O usuário publica um projeto |
| [UC05: Apagar projeto](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC05) | O usuário apaga um projeto  |
| [UC06: Visualizar projetos](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC06) | O visitante ou usuário visualiza um projeto  |
| [UC07: Visualizar projetos por categorias](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC07) | O visitante ou usuário visualiza um projeto pela categoria em que ele está inserido |
| [UC08: Denunciar projeto](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC08) | O visitante ou usuário denuncia um projeto |
| [UC09: Avaliar projeto](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC09) | O visitante ou usuário avalia um projeto |
| [UC10: Comentar projeto](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC10) | O visitante ou usuário comenta um projeto |
| [UC11: Comentar projeto com gif](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC11) | O visitante ou usuário comenta um projeto utilizando um gif |
| [UC12: Comentar projeto com imagem](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC12) | O visitante ou usuário comenta um projeto utilizando uma imagem |
| [UC13: Visualizar Comentários](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC13) | O visitante ou usuário visualiza comentários de um projeto |
| [UC14: Visualizar Comentários por categoria](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC14) | O visitante ou usuário visualiza comentários de um projeto pela categoria do comentário |
| [UC15: Responder Comentário](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC15) | O visitante ou usuário responde a um comentário de um projeto |
| [UC16: Avaliar Comentário](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC16) | O visitante ou usuário avalia um comentário de um projeto |
| [UC17: Denunciar Comentário](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC17) | O visitante ou usuário denuncia um comentário de um projeto |
| [UC18: Deletar Comentário](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC18) | O usuário logado deleta um de seus comentários |
| [UC20: Compartilhar link do projeto em Rede Social](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC20) | O usuário compartilha um projeto em uma rede social |
| [UC21: Compartilhar no Google+](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC21) | O usuário compartilha um projeto no Google+ |
| [UC22: Compartilhar no Facebook](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC22) | O usuário compartilha um projeto no Facebook |
| [UC23: Compartilhar no Twitter](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC23) | O usuário compartilha um projeto  no Twitter |
| [UC24: Solicitar participação em projeto](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC24) | O usuário solicita participação em um projeto |
| [UC25: Pesquisar projeto](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC25) | O usuário ou visitante faz uma busca visando encontrar um projeto |
| [UC26: Acessar meu perfil](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC26) | O usuário acessa a página do seu perfil |
| [UC27: Acessar meus projetos](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC27) | O usuário acessa a página do seu perfil |
| [UC28: Acessar projetos avaliados](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC28) | O usuário acessa a página que contem os projetos aos quais ele avaliou |
| [UC29: Acessar meus comentários](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC29) | O usuário acessa a página que contem os projetos aos quais ele comentou |
| [UC30: Configurar minha conta](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC30) | O usuário acessa a página de configuração da sua conta |
| [UC31: Voltar ao topo](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC31) | O usuário ou visitante acessa a página inicial do sistema |
| [UC32: Ver notificações](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC32) | O usuário visualiza as notificações referentes ao seu perfil |
| [UC33: Gerenciar usuários](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC33) | O administrador gerncia os usuário |
| [UC34: Moderar comentários](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC34) | O administrador modera os Comentários |
| [UC35: Moderar projetos](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC35) | O administrador modera os projetos |
| [UC36: Abrir projeto](https://github.com/CodeCollegeGroup/CodeCollege/wiki/UC36) | o usuário ou visitante visualiza	 detalhes da publicação do projeto |


### 5. Visão Lógica

<p align="justify">O sistema utiliza a base da arquitetura MTV e design responsivo, em que o site se adapta ao browser do usuário, ou seja, todos os tipos de usuários podem acessar os dados a partir do navegador. Os três  tipos de usuários, quando realizarem acesso ao site, terão contato com a view, que realizará uma requisição, executando as ações lógicas.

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

