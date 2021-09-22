## O que é Domain-Driven Design (DDD) ?

O DDD é uma metodologia para modelagem de software e processos, que aplica o conceito de domínios para administrar a complexidade do desenvolvimento de sistemas. O DDD afirma que a estrutura (tanto organizacional como lógica) e a linguagem (tanto verbal como computacional) devem representar, com o máximo de exatidão possível, o domínio ao qual estão associadas.

## Qual é o objetivo do DDD?

Como toda estratégia de modelagem de software, o DDD busca produzir um sistema de acordo com as necessidades e requisitos de negócio. O diferencial do DDD, no entanto, está em sua filosofia. Na perspectiva do DDD, o principal desafio da engenharia de software reside na **complexidade** dos sistemas em si, que se agrava à medida que eles crescem. 

## Sob a perspectiva do DDD, o que é complexidade?

Comumente, entendemos complexidade como um elemento técnico ou tecnológico (por exemplo: "_precisamos de ferramenta X para poder fazer Y!_"). No entanto, o DDD enxerga a complexidade como algo subjacente ao desenho do sistema, ou seja, é um problema de modelagem.

## Na visão do DDD, o que é modelagem/design?

De forma geral, design pode ser definido como o processo de aquisição, organização e comunicação do conhecimento para desenvolver um sistema.

## Se o DDD entende a complexidade como um problema de design, quais fatores contribuem para o surgimento destes problemas?

Para o DDD, as causas-raiz dos problemas de modelagem estão intrinsecamente ligadas ao modo como nossas equipes estão organizadas e se comunicam. A lei de Conway, frequentemente citada pelos proponentes do DDD, sintetiza esta preocupação:

> "**_A arquitetura de um sistema é sempre uma cópia da estrutura de comunicação da organização que o desenvolveu._**"

<br>
<img src="https://images.prismic.io/sketchplanations/6fb270e5-9fc4-4506-b78f-8e4db9aec175_175174474143.jpg?auto=format&ixlib=react-9.0.3&h=1887.557603686636&w=1600&q=75&dpr=1" width="600"/>
<br><br>

Observe o exemplo ilustrado acima: o _layout_ escolhido para formar e organizar nossas equipes reflete no modelo do sistema que estas equipes desenvolverão. Quando dividimos nossas equipes em times menores, focados em domínios específicos, é comum que os sistemas desenvolvidos por essas equipes sejam menores e modulares, enquanto equipes maiores tenderão a desenvolver sistemas maiores e monolíticos.

## Alguns dos principais desafios de um bom design de software

:x: **Tentar resolver problemas de modelagem com tecnologias**: É comum recorrermos a _frameworks_, ferramentas e tecnologias para cobrir ou sanar problemas de design em aplicações. Esta ação (ainda que bem intencionada) geralmente cria efeitos colaterais, desencadeando novos problemas. Isso acontece porque, quando colocamos a tecnologia antes da modelagem, estamos aplicando uma solução imediata, que não leva em consideração as dependências externas e a visão geral do produto a médio e longo prazo. É importante que nossa solução nasça do design e que as tecnologias sejam vistas como facilitadoras para materializar a solução que desenhamos.

:x: **Modelar os dados sem entender profundamente as necessidades do produto**: É importante que priorizemos adquirir e mapear o maior volume de conhecimento possível acerca do produto antes de iniciar a modelagem dos dados, pois é o entendimento do produto que nos capacita a interpretar os dados da forma correta.

:heavy_check_mark: **Nomear objetos, funções e módulos é coisa SÉRIA**: O DDD acredita que a linguagem é a **peça-chave** da modelagem de sistemas, pois o vocabulário do produto é o elemento responsável por associar os modelos abstratos com o código-fonte. Ou seja, a linguagem é a ponte que conecta o design com a implementação do produto no mundo real.

:heavy_check_mark: **Não existe ausência de design, apenas design efetivo ou design ruim**: Há uma falsa ideia de que é perfeitamente possível construir software isento de design. Alguns dizem que "_se nos atermos apenas ao código e a implementação, chegaremos a uma solução mais simples, livre dos desafios de modelagem_". No entanto, observe que a própria abordagem de concentrar-se na implementação não deixa de ser uma filosofia de design. Ou seja, **todo** software possui design, seja ele efetivo ou ruim.

:warning: **Lembre-se, a modelagem efetiva nos conduz ao entendimento correto do produto e possibilita o desenvolvimento de software que supre as necessidades de negócio de forma escalável e flexível!**