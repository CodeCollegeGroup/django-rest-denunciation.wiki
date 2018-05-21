## Histórico de Revisão

| Data | Responsável | Versão | Mudança realizada |
|:----:| ----------- |:------:| ----------------- |
| **20/05/18** | Francisco, Vinicius | 0  | Concepção framework  |

## Introdução

 <p>  Em sistemas que utilizam o fator social, tais como as redes sociais, é muito comum verificar a presença da funcionalidade de denúncia. Tais sistemas podem achar útil definir uma política de uso para seus usuários. Porém problemas inerentes a essa prática surgem quando a questão sobre como garantir que essa política seja cumprida é levantada .</p> 
<p>É muito comum ver sistemas como esses possuírem milhares de usuários, que podem realizar a postagem de dezenas de conteúdos diariamente. Ter uma equipe específica para fiscalizar cada uma desses conteúdos em busca de possíveis desvios da conduta torna-se um trabalho praticamente impossível devido sua granularidade. </p>
<p>Dito isto, muitos sistemas optam por implementar o sistema de denúncias, devido à sua capacidade de utilizar da própria quantidade de usuários para resolver tal problema. Em geral funciona da seguinte forma: Quando um usuário ao navegar no sistema percebe que algum conteúdo postado por outro encontra-se inadequado segundo as regras de conduta, ele realiza por meio de recurso específico, uma denúncia. 
Como tal funcionalidade é muito utilizada, um framework que a encapsule pode tornar o trabalho dos desenvolvedores desses sistemas mais fácil. </p> 

## Descrição

<p> A estrutura do framework pode ser visualizada no seguinte diagrama de classes </p>


<img src="https://github.com/CodeCollegeGroup/FeedBackFramework/wiki/images/DiagramaDeClassesComHotspots.png" style="height:800px;" alt="diagrama"> 

### Hotsposts

<p> <b> Denúncia:  </b> Classe abstrata que ficará responsável por representar uma denúncia geral. O usuário poderá fazer uso dessa classe para especializa-la conforme o contexto de sua aplicação.  </p>

<p> <b> Denunciável:  </b> A princípio a classe denunciável identifica os objetos do domínio do usuário que podem ser denunciados. Além disso, possui em sua interface o método "aoResolver" que é uma <i> callback </i>  que é executada após uma denúncia ter sido resolvida. </p>

<p> <b> Denuciador </b> Semelhante ao hotspot Denunciável, esta classe abstrata identifica os objetos do domínio do usuário que pode realizar uma denúncia. Além disso, define em sua interface o método "realizarDenuncia" que é uma <i> CallBack </i> que é executada durante a denúncia de algum objeto denunciável. Posteriormente esta classe poderá ser evoluída a fim de realizar a função de uma <i> factory method </i> de denúncias. </p>

<p> <b> ResoluçãoStrategy: </b>  Toda vez que for solicitado a chamada de método "aoResolver" do <i> hotspot </i>  Denunciavel, será feita também uma chamada ao método "resolver" que poderá ser especializado pelo usuário. </b>  
