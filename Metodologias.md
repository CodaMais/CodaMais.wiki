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

<hr />

<h3 id="sumrio">Sumário</h3>

<p><a href="#1-introdução">1. Introdução</a> <br />
<a href="#2-metodologias-utilizadas">2. Metodologias Utilizadas</a>  <br />
&nbsp;&nbsp;<a href="#21-scrum">2.1 Scrum</a><br />
&nbsp;&nbsp;<a href="#22-extreme-programming-xp">2.2 eXtreme Programming (XP)</a></p>
<hr />

<h2 id="1introduo"><strong>1. Introdução</strong></h2>

<p align = "justify">Este documento tem como objetivo explicar as metodologias utilizadas no projeto <a href="https://github.com/CodaMais/CodaMais/wiki">CodaMais</a>, para a disciplina de Técnicas de Programação, bem como suas adaptações e mudanças.</p>

<h2 id="2metodologiasutilizadas"><strong>2. Metodologias utilizadas</strong></h2>

<p align = "justify">As metodologias aqui descritas foram escolhidas em conjunto pela equipe de desenvolvimento, de modo a atender as necessidades do projeto. Tais processos foram adaptados para melhor se adequarem à realidade dos desenvolvedores, levando em consideração os aspectos avaliados na disciplina de Técnicas de Programação.</p>

<h3 id="21scrum"><strong>2.1 Scrum</strong></h3>

<p align = "justify"><em>Scrum</em> é uma metodologia ágil para gerenciamento de projetos. Nela, os projetos são divididos em várias funcionalidades, as quais são desenvolvidas durante um período de tempo determinado.</p>

<p align = "justify">O <em>scrum</em> foi escolhido por ser um processo iterativo e adaptável. Além disso, a metodologia é adequada ao tamanho do projeto e à quantidade de integrantes da equipe.</p>

<h4 id="211papis">2.1.1 <strong>Papéis</strong></h4>

<ul>
<li><p align = "justify"><em><strong>Scrum Master:</strong></em>  O <em>scrum master</em> é o responsável por assegurar que a equipe siga as práticas da metodologia, removendo os obstáculos que atrapalham a produtividade da equipe. Ele deve facilitar a realização das reuniões, o contato com os interessados no projeto e manter as informações sobre o projeto organizadas e disponíveis para o time. No projeto CodaMais, o <em>scrum master</em> muda a cada <em>sprint</em>, sendo ele o responsável por garantir a realização de todos os eventos e por organizar a lista de atividades e seu progresso. Também é sua responsabilidade analisar o código que está sendo desenvolvido, verificando se cada <em>pull request</em> atende à política de aprovação de código descrita no <a href="https://github.com/CodaMais/CodaMais/wiki/Plano-de-Gerenciamento-e-Configura%C3%A7%C3%A3o-de-Software">Plano de Gerenciamento e Configuração de Software</a>. Ele também deve documentar, as informações relevantes do planejamento e os resultados de cada ciclo de desenvolvimento.</p></li>

<li><p align = "justify"><em><strong>Product Owner:</strong></em> O <em>product owner</em> é quem possui conhecimento sobre o negócio no qual o projeto está inserido. É ele que descreve os requisitos que o projeto deve cumprir, priorizando cada uma das funcionalidades do produto. Como o CodaMais não possui cliente, a equipe de desenvolvimento considerou este papel irrelevante para o projeto, sendo a própria equipe responsável por definir os requisitos e priorizá-los.</p></li>

<li><p align = "justify"><em><strong>Scrum Team:</strong></em> O time <em>scrum</em> é responsável pela execução do projeto, desenvolvendo todos os requisitos levantados pelo <em>product owner</em>. A equipe define a forma como as atividades serão realizadas e também a ordem de realização das funcionalidades num ciclo de desenvolvimento, respeitando a prioridade. No CodaMais, a equipe <em>scrum</em> possui mais responsabilidades, de modo que os desenvolvedores devam definir todos os requisitos do produto, e priorizá-los.</p></li>
</ul>

<h4 id="212eventos">2.1.2 <strong>Eventos</strong></h4>

<ul>
<li><p align = "justify"><em><strong>Sprint:</strong></em> Uma <em>sprint</em> é, no <em>scrum</em>, um ciclo de desenvolvimento de tempo determinado, onde as funcionalidades de um projeto são, de fato, desenvolvidas. Para o <em>CodaMais</em>, o tempo de cada sprint foi definido para duas semanas. Esse tempo foi escolhido pela equipe, porque uma sprint mais longa possibilita um maior estudo da linguagem na qual o projeto irá ser realizado, além de permitir uma adaptação segura dos membros à forma como a equipe funciona.</p></li>

<li><p align = "justify"><em><strong>Daily Scrum:</strong></em> O <em>daily scrum</em> é uma reunião realizada diariamente durante a <em>sprint</em>. O objetivo desta reunião é manter todos os membros atualizados sobre o que foi feito no dia anterior, as dificuldades que estão sendo encontradas e o que foi planejado para o dia em questão. A equipe do projeto definiu que, caso não seja possível realizar a reunião presencialmente por conta de diferenças nos horários, ela deve ser realizada digitalmente, utilizando um dos meios de comunicação listadas no <a href="https://github.com/CodaMais/CodaMais/wiki/Plano-de-Gerenciamento-de-Ferramentas">Plano de Gerenciamento de Ferramentas</a>.</p></li>

<li><p align = "justify"><em><strong>Sprint Planning Meeting:</strong></em> A reunião de planejamento da <em>sprint</em> acontece no início de cada uma delas. Nesta reunião, o <em>product owner</em> prioriza quais funcionalidades que irão ser desenvolvidas. Porém, como foi decidido que este papel não seria adotado no projeto, a responsabilidade da priorização foi transferida para o time de desenvolvimento. A <em>sprint review meeting</em> é realizada presencialmente, porém, a equipe de desenvolvimento definiu que a reunião pode ser realizada remotamente caso seja necessário.</p></li>

<li><p align = "justify"><em><strong>Sprint Review Meeting:</strong></em> Esta reunião é realizada no fim de cada sprint, onde o <em>scrum team</em> mostra quais foram as funcionalidades desenvolvidas durante a <em>sprint</em>, e quais metas foram alcançadas. No CodaMais, a equipe de desenvolvimento definiu que a reunião pode ser realizada remotamente caso seja necessário.</p></li>

<li><p align = "justify"><em><strong>Sprint Retrospective:</strong></em> É uma reunião realizada ao final da <em>sprint</em>, onde a equipe identifica o que funcionou, quais foram os pontos positivos e quais foram os pontos negativos.</p></li>
</ul>

<h4 id="213artefatos">2.1.3 <strong>Artefatos</strong></h4>

<ul>
<li><p align = "justify"><em><strong>Product Backlog:</strong></em> É uma lista das funcionalidades que irão ser desenvolvidas no projeto, definidas e priorizadas pelo <em>product owner</em>. No CodaMais, este <em>backlog</em> será feito por completo pelo <em>scrum team</em> na fase de planejamento, já que o escopo é bem definido e o papel de <em>product owner</em> não foi utilizado.</p></li>

<li><p align = "justify"><em><strong>Sprint Backlog:</strong></em> Este <em>backlog</em> é originado da reunião de planejamento da <em>sprint</em>, onde são definidas quais funcionalidades serão construídas ao longo do ciclo de desenvolvimento, seguindo a ordem de prioridade escolhida pelo <em>scrum team</em>.</p></li>
</ul>

<h3 id="22extremeprogrammingxp"><strong>2.2 eXtreme Programming (XP)</strong></h3>

<p align = "justify"><em>eXtreme Programming</em> é uma metodologia de desenvolvimento de software que tem como objetivo criar produtos com uma maior qualidade. Muitas das regras desta metodologia são similares aos eventos utilizados no <em>scrum</em> e se relacionam com boas práticas de programação. Assim, o objetivo da disciplina pode ser alcançado de maneira mais eficiente.</p>

<p align = "justify">Entre as diversas práticas do XP, serão utilizadas no projeto:</p>

<ul>
<li><p align = "justify"><em><strong>User Stories:</strong></em> As histórias de usuário são, normalmente, cartões que descrevem uma funcionalidade e indicam o objetivo em relação a desenvolvedores, usuários, ou outros envolvidos com o projeto. No CodaMais, as histórias são definidas pelo <em>scrum team</em> no formato "Eu, como <strong><em>_</strong>, desejo <strong></em><em></strong> para <strong></em>_</strong>.", sendo detalhadas posteriormente no <em>sprint backlog</em>.</p></li>

<li><p align = "justify"><em><strong>Pair Programming:</strong></em> A programação pareada é uma prática que sugere que todo código seja feito em pares, com o objetivo de encontrar erros durante o período de desenvolvimento. </p></li>

<li><p align = "justify"><em><strong>Continuous Integration</strong></em> A integração contínua é uma prática utilizada para garantir a consistência do código, mesmo que existam diversos desenvolvedores trabalhando no mesmo. No projeto, a integração continua será realizada com o auxílio da ferramenta <em>Travis</em>, descrita no <a href="https://github.com/CodaMais/CodaMais/wiki/Plano-de-Gerenciamento-de-Ferramentas">Palno de Gerenciamento de Ferramentas</a>.</p></li>
</ul>