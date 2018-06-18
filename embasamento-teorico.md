# Embasamento téorico


## Modelo de maturidade de Richardson


Para a execução do presente projeto buscou-se desenvolver uma api rest. Porém para tanto, escolheu-se que tal api deveria seguir um modelo chamado de modelo de maturidade de richardson. Nesse modelo constam diretrizes necessárias para se alcançar uma api de alta ordem. 

## Níveis de maturidade de uma API Rest

De acordo com FOWLER(1814), uma api pode estar em uma, dentre três níveis de maturidade. Onde o terceiro nível é destacado como a ‘glória do rest’.

No primeiro nível, 0, a api provê ao usuário apenas uma forma de interação utilizando o protocolo HTTP. Portanto ainda não se faz uso de nenhum mecanismo da web, tais como verbos ou acesso específicos. 

Já no nível 1, é possível perceber a presença de exposição de pontos de acessos a diferentes recursos dentro da api. Neste ponto o usuário é beneficiado por meio da escolha de qual recurso dentro da api irá interagir. 

O nível 2 é caracterizado pelo uso de verbos http e mensagens de erros específicas. O uso dos verbos(GET,DELETE,POST,etc..) constitui uma forma de separar as operações sobre os recursos da API segundo uma perspectiva de segurança. Por exemplo, operações feitas sobre o verbo GET, podem ser consideradas operações seguras, uma vez que não são capazes de causar alterações nos dados. Neste ponto os referidos verbos são utilizados muito próximos do que significam dentro do http, como Fowler destaca. Além disso, nesta fase existe também a preocupação com o uso de respostas que informam ao usuário sobre os resultados das operações. 

No último nível, além de possuir todas as preocupações dos níveis anteriores, utiliza-se da abstração chamada HATEOAS(Hypertext As The Engine Of Application State), que em português poderia ser traduzido como HiperTexto como mecanismo de estados de aplicação. O que isso significa é que, toda operação realizada pelo usuário da api, deve possuir informações sobre o que se é possível fazer em seguida partindo-se daquele ponto. Tecnicamente falando, isso significa expor ao usuários URIs nas respostas do pedido que  podem ser usadas para continuar operações.

## Bibliografia

* https://martinfowler.com/articles/richardsonMaturityModel.html, último acesso em: 17/06/2018.
