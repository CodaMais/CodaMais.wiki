## Revision History

| Date | Version | Description | Author(s) |
|:-------:|:--------:|:------:|:-------:|
| 20/03/2017 | 1.0 | Introduction | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.1 | Methodologies Used | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.2 | Methodologies Used (Scrum) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.3 | Events (Sprint) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.4 | Events (Daily Scrum) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.5 | Events (Sprint Planning Meeting) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.6 | Roles (Scrum Master) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.7 | Roles (Product Owner) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.8 | Roles (Scrum Team) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 1.9 | Events (Sprint Review Meeting) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 2.0 | Events (Sprint Retrospective) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 2.1 | Artifacts (Product Backlog, Sprint Backlog) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 2.2 | Methodologies Used (XP) | Roger Lenke, Allan Jefrey |
| 20/03/2017 | 2.3 | Práticas (XP) | Roger Lenke, Allan Jefrey |

------------------------------------

### Contents

[1. Introduction](#1-introduction)  
[2. Methodologies Used](#2-methodologies-used)  
&nbsp;&nbsp;[2.1 Scrum](#21-scrum)  
&nbsp;&nbsp;[2.2 eXtreme Programming (XP)](#22-extreme-programming-xp)

------------------------------------
## 1. Introduction

Este documento tem como objetivo explicar as metodologias utilizadas no projeto [CodaMais][CodaMais], para a disciplina de Técnicas de Programação, bem como suas adaptações e mudanças.

## 2. Methodologies Used

The methodologies described here were chosen jointly by the development team in order to meet the needs of the project. The processes were adapted to better suit the needs of the developers, taking into consideration the aspects evaluated in the course of Programming Techniques.

### **2.1 Scrum**

*Scrum* é uma metodologia ágil para gerenciamento de projetos. Nela, os projetos são divididos em várias funcionalidades, as quais são desenvolvidas durante um período de tempo determinado.

O *scrum* foi escolhido por ser um processo iterativo e adaptável. Além disso, a metodologia é adequada ao tamanho do projeto e à quantidade de integrantes da equipe.

#### 2.1.1 **Roles**

* _**Scrum Master:**_  O *scrum master* é o responsável por assegurar que a equipe siga as práticas da metodologia, removendo os obstáculos que atrapalham a produtividade da equipe. Ele deve facilitar a realização das reuniões, o contato com os interessados no projeto e manter as informações sobre o projeto organizadas e disponíveis para o time. No projeto CodaMais, o *scrum master* muda a cada *sprint*, sendo ele o responsável por garantir a realização de todos os eventos e por organizar a lista de atividades e seu progresso. Também é sua responsabilidade analisar o código que está sendo desenvolvido, verificando se cada *pull request* atende à política de aprovação de código descrita no [Plano de Gerenciamento e Configuração de Software][Plano de Gerenciamento e Configuração de Software]. Ele também deve documentar, as informações relevantes do planejamento e os resultados de cada ciclo de desenvolvimento.

* _**Product Owner:**_ The * product owner * is the one who has the knowledge about the business in which the project is inserted. It describes the requirements that the project must fulfill, giving priority to each of the product's functionalities. As this project does not have a client, the development team considered this role irrelevant to the project, and the team itself is responsible for defining the requirements and prioritizing them.

* _**Scrum Team:**_ The *scrum* team is responsible for the execution of the project, developing all the requirements raised by the *product owner*. The team defines how the activities will be performed and the order of accomplishment of the functionalities in a development cycle, respecting the priority. In this project, the *scrum* team has more responsibilities, so developers must set all product requirements, and prioritize them.

#### 2.1.2 **Events**

* _**Sprint:**_ Uma *sprint* é, no *scrum*, um ciclo de desenvolvimento de tempo determinado, onde as funcionalidades de um projeto são, de fato, desenvolvidas. Para o *CodaMais*, o tempo de cada sprint foi definido para duas semanas. Esse tempo foi escolhido pela equipe, porque uma sprint mais longa possibilita um maior estudo da linguagem na qual o projeto irá ser realizado, além de permitir uma adaptação segura dos membros à forma como a equipe funciona.

* _**Daily Scrum:**_ O *daily scrum* é uma reunião realizada diariamente durante a *sprint*. O objetivo desta reunião é manter todos os membros atualizados sobre o que foi feito no dia anterior, as dificuldades que estão sendo encontradas e o que foi planejado para o dia em questão. A equipe do projeto definiu que, caso não seja possível realizar a reunião presencialmente por conta de diferenças nos horários, ela deve ser realizada digitalmente, utilizando um dos meios de comunicação listadas no [Plano de Gerenciamento de Ferramentas][Plano de Gerenciamento de Ferramentas].

* _**Sprint Planning Meeting:**_ A reunião de planejamento da *sprint* acontece no início de cada uma delas. Nesta reunião, o *product owner* prioriza quais funcionalidades que irão ser desenvolvidas. Porém, como foi decidido que este papel não seria adotado no projeto, a responsabilidade da priorização foi transferida para o time de desenvolvimento. A *sprint review meeting* é realizada presencialmente, porém, a equipe de desenvolvimento definiu que a reunião pode ser realizada remotamente caso seja necessário.

* _**Sprint Review Meeting:**_ Esta reunião é realizada no fim de cada sprint, onde o *scrum team* mostra quais foram as funcionalidades desenvolvidas durante a *sprint*, e quais metas foram alcançadas. No CodaMais, a equipe de desenvolvimento definiu que a reunião pode ser realizada remotamente caso seja necessário.

* _**Sprint Retrospective:**_ É uma reunião realizada ao final da *sprint*, onde a equipe identifica o que funcionou, quais foram os pontos positivos e quais foram os pontos negativos.

#### 2.1.3 **Artifacts**

* _**Product Backlog:**_ É uma lista das funcionalidades que irão ser desenvolvidas no projeto, definidas e priorizadas pelo *product owner*. No CodaMais, este *backlog* será feito por completo pelo *scrum team* na fase de planejamento, já que o escopo é bem definido e o papel de *product owner* não foi utilizado.

* _**Sprint Backlog:**_ Este *backlog* é originado da reunião de planejamento da *sprint*, onde são definidas quais funcionalidades serão construídas ao longo do ciclo de desenvolvimento, seguindo a ordem de prioridade escolhida pelo *scrum team*.

### **2.2 eXtreme Programming (XP)**

*eXtreme Programming* is a software development methodology that aims to create high-quality products. Many of the rules of this methodology are similar to the events used in the scrum and relate to good programming practices. Thus, the objective of the course can be achieved more efficiently.

Entre as diversas práticas do XP, serão utilizadas no projeto:

* _**User Stories:**_ As histórias de usuário são, normalmente, cartões que descrevem uma funcionalidade e indicam o objetivo em relação a desenvolvedores, usuários, ou outros envolvidos com o projeto. No CodaMais, as histórias são definidas pelo *scrum team* no formato "Eu, como ______, desejo ______ para ______.", sendo detalhadas posteriormente no *sprint backlog*.


* _**Pair Programming:**_ A programação pareada é uma prática que sugere que todo código seja feito em pares, com o objetivo de encontrar erros durante o período de desenvolvimento. 


* _**Continuous Integration**_ The continuous integration is a practice used to ensure the consistency of the code, even though there are many developers working on it. In the project, the continuous integration will be accomplished using the *Travis* tool, that is described in the [Tool Management Plan][Tool Management Plan].




[CodaMais]:https://github.com/CodaMais/CodaMais/wiki
[Tool Management Plan]:https://github.com/CodaMais/CodaMais/wiki/Tool-Management-Plan
[Plano de Gerenciamento e Configuração de Software]:https://github.com/CodaMais/CodaMais/wiki/Plano-de-Gerenciamento-e-Configura%C3%A7%C3%A3o-de-Software