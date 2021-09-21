## O que é Domain-Driven Design (DDD) ?

O DDD é uma metodologia para modelagem de software e processos, que aplica o conceito de domínios para melhor administrar a complexidade do design de sistemas. O DDD afirma que a estrutura (tanto organizacional como lógica) e a linguagem (tanto verbal como computacional) devem representar, com o máximo de exatidão possível, o domínio ao qual estão associadas.

## Mas, o que é um domínio?

A definição geral de domínio é "_uma esfera de conhecimento e/ou atividade_". Trazendo este conceito para a perspectiva da engenharia de software, pode-se então definir o domínio como "_uma esfera de conhecimento e/ou atividade cuja lógica da aplicação está situada e adequadamente contextualizada_".

## Na visão do DDD, o que é design?

De forma simples e geral, design pode ser definido como o processo de aquisição, organização e comunicação do conhecimento para desenvolver um sistema.

## Qual é o objetivo do DDD?

Como toda estratégia de design de software, o DDD visa modelar um sistema de acordo com as necessidades e requisitos de negócio. O diferencial do DDD, no entanto, está em sua filosofia. Na visão do DDD, o principal desafio da engenharia de software reside na **complexidade** dos sistemas em si, que se agrava à medida que eles crescem. 

## Sob a perspectiva do DDD, o que é complexidade?

Comumente, entendemos complexidade como uma dificuldade técnica ou tecnológica (por exemplo: "_precisamos de tecnologia X para poder fazer Y!_"). No entanto, o DDD enxerga a complexidade como algo menos evidente e mais conceitual, sendo vista como uma falha na modelagem do problema e no entendimento do domínio ao qual a aplicação pertence. Em outras palavras, o DDD vê o problema da complexidade como um erro de design.

## Se o DDD entende a complexidade como um erro de design, quais fatores contribuem para esta falha?

Para o DDD, as causas-raiz dos problemas de modelagem estão intrinsecamente ligadas ao modo como nossas equipes estão organizadas e se comunicam. A lei de Conway, frequentemente citada pelos proponentes do DDD, sintetiza esta preocupação de forma bastante clara:

> "**_A arquitetura de um sistema é sempre uma cópia da estrutura de comunicação da organização que o desenvolveu._**"

<img src="https://i.imgur.com/oAMEeg7.jpg" width="600"/>

## Outros impeditivos para um bom design

* **Tentar resolver problemas de modelagem, regras de negócio ou design com tecnologias**: Existe uma tendência natural em recorrer a frameworks, ferramentas e tecnologias para cobrir ou sanar um problema de negócio. Esta ação (ainda que bem intencionada) geralmente cria efeitos colaterais, desencadeando novos problemas. Isso acontece porque, quando colocamos a tecnologia na frente do design, estamos aplicando uma solução imediata, que não leva em consideração as dependências externas e a visão geral do produto a médio e longo prazo. É importante que nossas soluções nasçam do design e que as tecnologias sejam apenas auxiliadoras para materializar tais soluções.