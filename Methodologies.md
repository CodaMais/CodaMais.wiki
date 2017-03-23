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

This document aims to describe the methodologies used in the [CodaMais] [CodaMais] project, for the course of Programming Techniques, as well as the adaptations and changes made to meet the needs of the project.

## 2. Methodologies Used

The methodologies described here were chosen jointly by the development team in order to meet the needs of the project. The processes were adapted to better suit the needs of the developers, taking into consideration the aspects evaluated in the course of Programming Techniques.

### **2.1 Scrum**

*Scrum* is an agile methodology for project management, which allows projects to be divided into several functionalities, which are developed over a given duration of time.

*Scrum* has been chosen because it allows the process to be iterative and adaptive. In addition, the methodology is appropriate to the size of the project and the number of team members.

#### 2.1.1 **Roles**

* _**Scrum Master:**_  O *scrum master* é o responsável por assegurar que a equipe siga as práticas da metodologia, removendo os obstáculos que atrapalham a produtividade da equipe. Ele deve facilitar a realização das reuniões, o contato com os interessados no projeto e manter as informações sobre o projeto organizadas e disponíveis para o time. No projeto CodaMais, o *scrum master* muda a cada *sprint*, sendo ele o responsável por garantir a realização de todos os eventos e por organizar a lista de atividades e seu progresso. Também é sua responsabilidade analisar o código que está sendo desenvolvido, verificando se cada *pull request* atende à política de aprovação de código descrita no [Plano de Gerenciamento e Configuração de Software][Plano de Gerenciamento e Configuração de Software]. Ele também deve documentar, as informações relevantes do planejamento e os resultados de cada ciclo de desenvolvimento.

* _**Product Owner:**_ The *product owner* is the one who has the knowledge about the business in which the project is inserted. It describes the requirements that the project must fulfill, giving priority to each of the product's functionalities. As this project does not have a client, the development team considered this role irrelevant to the project, and the team itself is responsible for defining the requirements and prioritizing them.

* _**Scrum Team:**_ The *scrum* team is responsible for the execution of the project, developing all the requirements raised by the *product owner*. The team defines how the activities will be performed and the order of accomplishment of the functionalities in a development cycle, respecting the priority. In this project, the *scrum* team has more responsibilities, so developers must set all product requirements, and prioritize them.

#### 2.1.2 **Events**

* _**Sprint:**_ A *sprint* in *scrum* is a cycle of development with a certain duration time, where the functionalities of a project are, in fact, developed. For this project, the duration of each sprint has been set for two weeks. This duration was chosen by the team, because a longer sprint allows a greater study of the language in which the project will be developed, besides allowing a safe adaptation of the members to the way the team works.

* _**Daily Scrum:**_ O *daily scrum* é uma reunião realizada diariamente durante a *sprint*. O objetivo desta reunião é manter todos os membros atualizados sobre o que foi feito no dia anterior, as dificuldades que estão sendo encontradas e o que foi planejado para o dia em questão. A equipe do projeto definiu que, caso não seja possível realizar a reunião presencialmente por conta de diferenças nos horários, ela deve ser realizada digitalmente, utilizando um dos meios de comunicação listadas no [Plano de Gerenciamento de Ferramentas][Plano de Gerenciamento de Ferramentas].

* _**Daily Scrum:**_ The *daily scrum* is a daily meeting during the sprint. The purpose of this meeting is to keep all members updated on what was done the day before, the difficulties that are being encountered and what was planned for that day. The project team has defined that if it is not possible to conduct the meeting in person due to differences in schedules, it must be held digitally using one of the tools for communication listed in the [Tool Management Plan][Tool Management Plan]

* _**Sprint Planning Meeting:**_ The sprint planning meeting happens at the beginning of each one. At this meeting, the *product owner* prioritizes which features to develop. However, as it was decided that this role would not be adopted in the project, the responsibility for prioritization was migrated to the development team. A *sprint review meeting* is held in person, however, the development team has defined that the meeting can be held remotely if necessary.

* _**Sprint Review Meeting:**_ This meeting is held at the end of each sprint, where the *scrum team* shows what features were developed during the sprint, and what goals were achieved. In the project, the development team has defined that the meeting can be held remotely if necessary.

*_**Sprint Retrospective:**_ This meeting held at the end of the *sprint*, where the team identifies what worked, what were the positive points and what were the negative ones.

#### 2.1.3 **Artifacts**

* _**Product Backlog:**_ It is a list of the features that will be developed in the project, defined and prioritized by the *product owner*. In the project, this *backlog* will be made entirely by the *scrum team* in the planning phase, since the scope is well defined and the role of *product owner* has been removed.

* _**Sprint Backlog:**_ This *backlog* comes from the sprint planning meeting, which defines which features will be developed along the development cycle, respecting the order of priority defined by the *scrum team*.

### **2.2 eXtreme Programming (XP)**

*eXtreme Programming* is a software development methodology that aims to create high-quality products. Many of the rules of this methodology are similar to the events used in the scrum and relate to good programming practices. Thus, the objective of the course can be achieved more efficiently.

Among the many practices of XP, the following will be used in the project:

* _**User Stories:**_ User stories are typically cards that describe a feature and indicate the purpose in relation to the developers, users, or others involved with the project. In the project, stories are defined by the *scrum team* in the following format "I, as ______, wish ______ to ______." and are detailed later in the *sprint backlog*.

* _**Pair Programming:**_ It is a practice that suggests that the code must be developed in pairs, thus contributing to the avoidance of possible errors. 

* _**Continuous Integration**_ The continuous integration is a practice used to ensure the consistency of the code, even though there are many developers working on it. In the project, the continuous integration will be accomplished using the *Travis* tool, that is described in the [Tool Management Plan][Tool Management Plan].

[CodaMais]:https://github.com/CodaMais/CodaMais/wiki
[Tool Management Plan]:https://github.com/CodaMais/CodaMais/wiki/Tool-Management-Plan
[Plano de Gerenciamento e Configuração de Software]:https://github.com/CodaMais/CodaMais/wiki/Plano-de-Gerenciamento-e-Configura%C3%A7%C3%A3o-de-Software