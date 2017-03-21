## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:-------:|:--------:|:------:|:-------:|
| 20/03/2017 | 1.0 | Introdução | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.1 | Metodologias Utilizadas | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.2 | Metodologias Utilizadas (Scrum) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.3 | Eventos (Sprint) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.4 | Eventos (Daily Scrum) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.5 | Eventos (Sprint Planning Meeting) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.6 | Papéis (Scrum Master) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.7 | Papéis (Product Owner) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.8 | Papéis (Scrum Team) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.9 | Eventos (Sprint Review Meeting) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 2.0 | Eventos (Sprint Retrospective) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 2.1 | Artefatos (Product Backlog, Sprint Backlog) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 2.2 | Metodologias Utilizadas (XP) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 2.3 | Práticas (XP) | Roger Lenke, Allan Jefrey |

------------------------------------

### Sumário

[1. Introdução](#1-introdução)  
[2. Metodologias Utilizadas](#2-metodologias-utilizadas)  
&nbsp;&nbsp;[2.1 Scrum](#21-scrum)  
&nbsp;&nbsp;[2.2 eXtreme Programming (XP)](#22-extreme-programming-xp)

------------------------------------
## **1. Introdução**

Este documento tem como objetivo explicar as metodologias utilizadas no projeto [CodaMais][CodaMais], para a disciplina de Técnicas de Programação, bem como suas adaptações e mudanças.

## **2. Metodologias utilizadas**

As metodologias aqui descritas foram escolhidas em conjunto pela equipe de desenvolvimento, de modo a atender as necessidades do projeto. Tais processos foram adaptados para melhor se adequarem à realidade dos desenvolvedores, levando em consideração os aspectos avaliados na disciplina de Técnicas de Programação.

### **2.1 Scrum**

*Scrum* é uma metodologia ágil para gerenciamento de projetos. Nela, os projetos são divididos em várias funcionalidades, as quais são desenvolvidas durante um período de tempo determinado.

O *scrum* foi escolhido por ser um processo iterativo e adaptável. Além disso, a metodologia é adequada ao tamanho do projeto e à quantidade de integrantes da equipe.

#### 2.1.1 **Papéis**

* _**Scrum Master:**_  O *scrum master* é o responsável por assegurar que a equipe siga as práticas da metodologia, removendo os obstáculos que atrapalham a produtividade da equipe. Ele deve facilitar a realização das reuniões, o contato com os interessados no projeto e manter as informações sobre o projeto organizadas e disponíveis para o time. No projeto CodaMais, o *scrum master* muda a cada *sprint*, sendo ele o responsável por garantir a realização de todos os eventos e por organizar a lista de atividades e seu progresso. Também é sua responsabilidade analisar o código que está sendo desenvolvido, verificando se cada *pull request* atende à política de aprovação de código descrita no [Plano de Gerenciamento e Configuração de Software][Plano de Gerenciamento e Configuração de Software]. Ele também deve documentar, as informações relevantes do planejamento e os resultados de cada ciclo de desenvolvimento.

* _**Product Owner:**_ O *product owner* é quem possui conhecimento sobre o negócio no qual o projeto está inserido. É ele que descreve os requisitos que o projeto deve cumprir, priorizando cada uma das funcionalidades do produto. Como o CodaMais não possui cliente, a equipe de desenvolvimento considerou este papel irrelevante para o projeto, sendo a própria equipe responsável por definir os requisitos e priorizá-los.

* _**Scrum Team:**_ O time *scrum* é responsável pela execução do projeto, desenvolvendo todos os requisitos levantados pelo *product owner*. A equipe define a forma como as atividades serão realizadas e também a ordem de realização das funcionalidades num ciclo de desenvolvimento, respeitando a prioridade. No CodaMais, a equipe *scrum* possui mais responsabilidades, de modo que os desenvolvedores devam definir todos os requisitos do produto, e priorizá-los.

#### 2.1.2 **Eventos**

* _**Sprint:**_ Uma *sprint* é, no *scrum*, um ciclo de desenvolvimento de tempo determinado, onde as funcionalidades de um projeto são, de fato, desenvolvidas. Para o *CodaMais*, o tempo de cada sprint foi definido para duas semanas. Esse tempo foi escolhido pela equipe, porque uma sprint mais longa possibilita um maior estudo da linguagem na qual o projeto irá ser realizado, além de permitir uma adaptação segura dos membros à forma como a equipe funciona.

* _**Daily Scrum:**_ O *daily scrum* é uma reunião realizada diariamente durante a *sprint*. O objetivo desta reunião é manter todos os membros atualizados sobre o que foi feito no dia anterior, as dificuldades que estão sendo encontradas e o que foi planejado para o dia em questão. A equipe do projeto definiu que, caso não seja possível realizar a reunião presencialmente por conta de diferenças nos horários, ela deve ser realizada digitalmente, utilizando um dos meios de comunicação listadas no [Plano de Gerenciamento de Ferramentas][Plano de Gerenciamento de Ferramentas].

* _**Sprint Planning Meeting:**_ A reunião de planejamento da *sprint* acontece no início de cada uma delas. Nesta reunião, o *product owner* prioriza quais funcionalidades que irão ser desenvolvidas. Porém, como foi decidido que este papel não seria adotado no projeto, a responsabilidade da priorização foi transferida para o time de desenvolvimento. A *sprint review meeting* é realizada presencialmente, porém, a equipe de desenvolvimento definiu que a reunião pode ser realizada remotamente caso seja necessário.

* _**Sprint Review Meeting:**_ Esta reunião é realizada no fim de cada sprint, onde o *scrum team* mostra quais foram as funcionalidades desenvolvidas durante a *sprint*, e quais metas foram alcançadas. No CodaMais, a equipe de desenvolvimento definiu que a reunião pode ser realizada remotamente caso seja necessário.

* _**Sprint Retrospective:**_ É uma reunião realizada ao final da *sprint*, onde a equipe identifica o que funcionou, quais foram os pontos positivos e quais foram os pontos negativos.

#### 2.1.3 **Artefatos**

* _**Product Backlog:**_ É uma lista das funcionalidades que irão ser desenvolvidas no projeto, definidas e priorizadas pelo *product owner*. No CodaMais, este *backlog* será feito por completo pelo *scrum team* na fase de planejamento, já que o escopo é bem definido e o papel de *product owner* não foi utilizado.

* _**Sprint Backlog:**_ Este *backlog* é originado da reunião de planejamento da *sprint*, onde são definidas quais funcionalidades serão construídas ao longo do ciclo de desenvolvimento, seguindo a ordem de prioridade escolhida pelo *scrum team*.

### **2.2 eXtreme Programming (XP)**

*eXtreme Programming* é uma metodologia de desenvolvimento de software que tem como objetivo criar produtos com uma maior qualidade. Muitas das regras desta metodologia são similares aos eventos utilizados no *scrum* e se relacionam com boas práticas de programação. Assim, o objetivo da disciplina pode ser alcançado de maneira mais eficiente.

Entre as diversas práticas do XP, serão utilizadas no projeto:

* _**User Stories:**_ As histórias de usuário são, normalmente, cartões que descrevem uma funcionalidade e indicam o objetivo em relação a desenvolvedores, usuários, ou outros envolvidos com o projeto. No CodaMais, as histórias são definidas pelo *scrum team* no formato "Eu, como ______, desejo ______ para ______.", sendo detalhadas posteriormente no *sprint backlog*.


* _**Pair Programming:**_ A programação pareada é uma prática que sugere que todo código seja feito em pares, com o objetivo de encontrar erros durante o período de desenvolvimento. 


* _**Continuous Integration**_ A integração contínua é uma prática utilizada para garantir a consistência do código, mesmo que existam diversos desenvolvedores trabalhando no mesmo. No projeto, a integração continua será realizada com o auxílio da ferramenta *Travis*, descrita no [Palno de Gerenciamento de Ferramentas][Plano de Gerenciamento de Ferramentas].




[CodaMais]:https://github.com/CodaMais/CodaMais/wiki
[Plano de Gerenciamento de Ferramentas]:https://github.com/CodaMais/CodaMais/wiki/Plano-de-Gerenciamento-de-Ferramentas
[Plano de Gerenciamento e Configuração de Software]:https://github.com/CodaMais/CodaMais/wiki/Plano-de-Gerenciamento-e-Configura%C3%A7%C3%A3o-de-Software