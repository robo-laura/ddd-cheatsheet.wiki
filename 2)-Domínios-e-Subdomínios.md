## O que é um domínio?

A definição geral de domínio é "_uma esfera de conhecimento e/ou atividade_". Na visão organizacional, o domínio pode ser entendido como a sua área de atuação, por exemplo:

* A FedEx realiza transporte e entrega de encomendas
* A PayPal é uma plataforma para efetuar pagamentos e cobranças
* A Netflix oferece um serviço de streaming de filmes e séries

Uma única organização pode atuar em múltiplos domínios. A Amazon, por exemplo, opera simultaneamente no comércio online varejista e nos serviços de infraestrutura de cloud por meio da AWS.

## O que é um subdomínio?

Para atingir os objetivos do domínio, é geralmente necessário que este domínio seja internamente dividido em múltiplos subdomínios. Um subdomínio é, essencialmente, uma área de atividade específica dentro do domínio. Juntos, os subdomínios compõem o domínio, isto é, o serviço que oferecemos ao cliente.

Cada subdomínio é uma peça que interage com os demais subdomínios para entregar o serviço que o domínio representa. Por exemplo, o domínio da FedEx é transportar e entregar encomendas, porém, para que isso aconteça, é necessário que ela tenha postos de atendimento, veículos de transporte, profissionais capacitados, marketing e muito mais. Cada um desses elementos pode ser entendido como um subdomínio. Individualmente, os subdomínios não trazem valor para o negócio, mas quando trabalham em conjunto, fornecem os recursos necessários para que o domínio ofereça um serviço competitivo.

## Tipos de subdomínio

### Core
Um subdomínio do tipo core representa o diferencial de nosso serviço. É a atividade dentro do domínio que nos distingue dos serviços oferecidos por outras organizações. Um subdomínio core pode realizar uma atividade inovadora ou de uma forma mais otimizada do que seus competidores oferecem.

Como exemplo, pense na Uber. Quando o seu serviço foi lançado no mercado, ele trouxe uma feature inédita: a possibilidade de compartilhar corridas com outras pessoas. No entanto, à medida que os seus concorrentes evoluíram, a Uber preocupou-se em tornar seu serviço mais otimizado, ampliando a funcionalidade de compartilhar corridas para selecionar motoristas que estavam indo para o mesmo destino que o usuário solicitou, reduzindo ainda mais o custo da viagem.

Em resumo, um subdomínio core é a fonte de vantagem competitiva do serviço oferecido. Ele não precisa ser necessariamente técnico ou inovador, mas deve oferecer algo superior ao que há disponível no mercado.

### Genérico
Subdomínios genéricos são aqueles caracterizados por atividades que são feitas da mesma forma em qualquer organização. São subdomínios necessários, porém não oferecem nenhum diferencial competitivo para o negócio. Tipicamente, quando se trata de subdomínios genéricos, recomenda-se utilizar soluções e estratégias difundidas e consolidadas pela indústria, pois não há ganho competitivo em criar uma solução nova.

Por exemplo, a grande maioria das aplicações necessita de um mecanismo de autenticação para garantir a segurança de seus usuários. No entanto, criar uma nova tecnologia de autenticação provavelmente resultará em muitos custos e desafios técnicos, ou seja, faz mais sentido adotar uma das soluções de autenticação disponíveis no mercado.

Perceba que, se uma empresa atua na área de cibersegurança e soluções de autenticação, o subdomínio do exemplo anterior seria do tipo core, pois a própria autenticação é o diferencial do serviço que a organização oferece. Isso significa que um subdomínio pode assumir um tipo diferente, dependendo de qual é o domínio no qual ele está inserido.

### Suporte
A principal característica de um subdomínio de suporte é a baixa complexidade de suas regras de negócio. Assim como os subdomínios genéricos, os domínios de suporte também não oferecem diferenciais competitivos, mas são importantes para que os demais subdomínios operem da forma correta. Geralmente, subdomínios de suporte realizam tarefas simples como catalogar um pequeno volume de dados, realizar ETLs de baixa complexidade e operações de cadastro, formulários, etc.

Considere uma empresa de publicidade e mídias digitais. Seus subdomínios core podem ser identificados como: otimizar a qualidade/eficácia de suas propagandas, identificar a melhor propaganda para cada público e minimizar o custo de divulgação. Porém, para atingir sucesso nesses subdomínios, a organização precisa catalogar seus materiais de divulgação. O modo como a empresa fará isso não cria um diferencial competitivo em relação a outros serviços disponíveis no mercado. No entanto, catalogar o material é de extrema importância para todos os outros processos que compõem este domínio.

## Distinguindo os tipos de subdomínio

* **Core**: Subdomínios do tipo core são complexos, pois trazem dentro de si o diferencial que o serviço oferece. Idealmente, reproduzir ou copiar o diferencial de uma organização deve ser algo bastante difícil, por causa da complexidade do problema que este diferencial soluciona (inovação), ou por causa da qualidade inigualável da solução que é prestada (otimização). **São estes os subdomínios que mais impactam o design de software**.
* **Genérico**: Subdomínios genéricos também são complexos, sendo esta a principal razão pela qual é recomendado que este tipo de domínio adote soluções já difundidas pela indústria, pois são problemas complexos que não trazem diferencial competitivo para a organização.
* **Suporte**: Subdomínios de suporte possuem baixa complexidade e geralmente estão associados a processos simples que dificilmente mudam com o tempo.

<img src="https://github.com/robo-laura/ddd-cheatsheet/blob/67a8cb1f4f04b9eb4abc9d88866d28bd30c18e59/img/2_1_subdomains.png" width="600"/>
<br><br>

## Identificando as fronteiras entre subdomínios
Um dos principais desafios ao modelar sistemas com DDD é entender em qual etapa um subdomínio termina e outro se inicia. Como pontapé inicial, é recomendado que observemos as estruturas já existentes para que possamos começar este mapeamento. Por exemplo, as equipes de marketing, comercial e financeiro são fortes indicativos de que atuam em áreas separadas e portanto podemos iniciar a divisão de subdomínios a com base nesses aspectos. Porém, ainda que esse seja um bom início do processo de modelagem, o problema se torna difícil conforme mergulhamos nos detalhes e processos internos. Até onde devemos dividir os processos em múltiplos subdomínios? Como saber quando é o momento de parar?

### Subdomínios são casos de uso correlacionados
De um ponto de vista técnico, subdomínios são apenas conjuntos de casos de uso que se relacionam. Tais casos de uso geralmente envolvem os mesmos atores e entidades, bem como manipulam as mesmas estruturas de dados. Considere o exemplo abaixo: Em uma empresa de e-commerce, os casos de uso para o gateway de pagamentos com cartão de crédito estão profundamente relacionados entre si, compartilhando os mesmos atores, entidades e estruturas de dados. Desta forma, todos estes casos de uso se encontram no mesmo subdomínio, que pode ser chamado de **pagamento com cartão de crédito**.

<img src="https://github.com/robo-laura/ddd-cheatsheet/blob/590f168ab901d98fa254e1813a9d9e505cf79757/img/2_2_sub_use_case.png" width="600"/>
<br><br>

### Foque no essencial!
O propósito dos subdomínios é desacoplar um número excessivo de processos a fim de facilitar as decisões de design. Entretanto, nem todo processo de negócio está ligado a software. Em alguns casos, até mesmo atividades que geram grande diferencial competitivo podem estar completamente desassociadas ao software desenvolvido pela organização.

Quando aplicamos o DDD, é importante lembrar que queremos mapear os processos que são importantes para o software. Ainda que existam partes importantes do negócio que estão fora da aplicação, o foco do DDD é entender o que queremos que o software faça. **Portanto, concentre-se nas regras de negócio que são importantes para que o software funcione de acordo com as expectativas definidas.**