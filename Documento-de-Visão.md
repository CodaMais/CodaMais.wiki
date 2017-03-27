## Histórico de Revisões

| Data       | Versão | Descrição                                                                | Autor(es)                               |
|------------|--------|--------------------------------------------------------------------------|-----------------------------------------|
| 17/03/2017 | 1.0    | Abertura do Documento.                                                   | Thiago Freire                           |
| 18/03/2017 | 1.1    | Introdução.                                                              | Thiago Freire, Roger Lenke e João Paulo |
| 18/03/2017 | 1.2    | Visão Geral do Produto.                                                  | Roger Lenke e João Paulo                |
| 18/03/2017 | 1.3    | Posicionamento e Visão do Usuário.                                       | Thiago Freire                           |
| 18/03/2017 | 1.4    | Principais Necessidades e Ambiente do Usuário.                           | Ronyell                                 |
| 18/03/2017 | 1.5    | Alternativas de Competição                                               | João Paulo e Igor Gabriel               |
| 18/03/2017 | 1.6    | Revisão, Complementos e Escopo                                           | Allan Jefrey                            |
| 18/03/2017 | 1.7    | Recursos.                                                                | Kairon Velozo                           |
| 18/03/2017 | 1.8    | Envolvidos.                                                              | João Paulo                              |
| 19/03/2017 | 1.9    | Oportunidade de Negócios, Sentença de Posição do Produto e Complementos. | Allan Jefrey                            |
| 20/03/2017 | 2.0    | Requisitos Não Funcionais. | Kairon Velozo                            |

## Sumário

[1. Introdução](#1-introdução)  
&nbsp;&nbsp;[1.1. Objetivos](#11-objetivos)  
&nbsp;&nbsp;[1.2. Escopo](#12-escopo)  
&nbsp;&nbsp;[1.3. Visão Geral do Documento](#13-visão-geral-do-documento)  
[2. Posicionamento](#2-posicionamento)  
&nbsp;&nbsp;[2.1. Oportunidade de Negócios](#21-oportunidade-de-negócios)  
&nbsp;&nbsp;[2.2. Descrição do Problema](#22-descrição-do-problema)  
&nbsp;&nbsp;[2.3. Sentença de Posição do Produto](#23-sentença-de-posição-do-produto)  
[3. Descrição do Usuário](#3-descrição-do-usuário)  
&nbsp;&nbsp;[3.1. Usuário](#31-usuário)  
&nbsp;&nbsp;[3.2. Principais Necessidades do Usuário](#32-principais-necessidades-do-usuário)  
&nbsp;&nbsp;[3.3. Ambiente do Usuário](#33-ambiente-do-usuário)  
&nbsp;&nbsp;[3.4. Alternativas e Competição](#34-alternativas-e-competição)  
[4. Envolvidos](#4-envolvidos)  
[5. Visão Geral do Produto](#5-visão-geral-do-produto)  
&nbsp;&nbsp;[5.1. Pespectiva do Produto](#51-pespectiva-do-produto)  
&nbsp;&nbsp;[5.2. Recursos do Produto](#52-recursos-do-produto)  
&nbsp;&nbsp;[5.3. Requisitos Não Funcionais](#53-requisitos-não-funcionais)  
[6. Referências](#6-referências) 

## 1. Introdução

### 1.1. Objetivos

<p align="justify">O objetivo deste documento é auxiliar a equipe de desenvolvimento, provendo uma visão mais alinhada do escopo do produto para os desenvolvedores. Também é objetivo deste documento validar a ideia central do sistema com o cliente, assim como promover o entendimento do leitor, seja ele usuário ou investidor, acerca da ideia central da plataforma.

### 1.2. Escopo

<p align="justify">Nos últimos anos o crescimento tecnológico vem fortalecendo a distribuição de informação ao redor do mundo. Dessa forma, fica cada vez mais fácil adquirir conhecimento sobre os mais diversos assuntos. Nesse contexto, o CodaMais foi idealizado com o objetivo de facilitar ainda mais aquisição de conhecimento, oferecendo uma fonte segura e interativa de informação a respeito da programação na linguagem C. Além disso, o sistema conta com técnicas de gamificação implementadas para tornar o aprendizado mais interessante, estimulando o estudante a continuar praticando.

### 1.3. Visão Geral do Documento

<p align="justify">Este documento contém detalhes a respeito das características do sistema a ser construído, esclarecendo os problemas que estimularam sua criação e as soluções a eles propostas.

<p align="justify">A organização se dá da seguinte forma: inicialmente estão esclarecidas as razões que influenciaram o desenvolvimento da aplicação, assim como a descrição dos envolvidos. Posteriormente, são apresentados os recursos do produto e suas funcionalidades.

## 2. Posicionamento

### 2.1. Oportunidade de Negócios

<p align="justify">O modelo tradicional de estudo, onde o professor expõe o conteúdo e o aluno  somente recebe a informação - na maioria dos casos de forma passiva -, está cada vez mais inadequado à realidade atual. Várias pessoas estudam de forma independente, buscando conhecimento a respeito de diversos assuntos que possam lhes interessar.

<p align="justify">Dessa forma, o CodaMais pode ser inserido no contexto do mercado de informação, de modo a apresentar conteúdos seguros, teoria e prática em um só lugar, uma forma de aprendizado independente e eficiente, bem como meios para manter o estudante interessado no conhecimento e constantemente praticando a programação em linguagem C para solucionar problemas lógicos que podem auxiliá-lo em problemas reais do dia a dia.

### 2.2. Descrição do Problema

| O problema seria        | A dificuldade em aprender e exercitar o uso da linguagem C das formas tradicionais,                                                                                                              |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| que afeta               | as pessoas que buscam aprender a programar nessa linguagem,                                                                                                                                      |
| cujo impacto é          | o baixo rendimento no aprendizado da linguagem, tanto de forma independente quanto acadêmica                                                                                                     |
| e uma boa solução seria | um software interativo que auxiliem os estudantes no aprendizado da linguagem C de uma forma intuitiva e simples, utilizando técnicas de gamificação para alcançar esse objetivo eficientemente. |

### 2.3. Sentença de Posição do Produto

| Para          | estudantes independentes                                                                                                                                                                                                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| que           | desejam aprender a programar ou praticar lógicas de programação utilizando Linguagem C,                                                                                                                                                                                                                                                                               |
| o CodaMais    | é uma aplicação Web,                                                                                                                                                                                                                                                                                                                                                      |
| que           | apresenta conteúdos seguros e exercícios com correção de código submetido referente a Linguagem C                                                                                                                                                                                                                                                                         |
| diferente de  | outros sites e ferramentas (<i>Uri Online Judge, Codecademy, Hackerrank</i>) que oferecem, em sua maioria, somente prática ou somente conteúdo em várias linguagens,                                                                                                                                                                                                             |
| nosso produto | é focado no aprendizado grátis e eficiente da Linguagem C, unindo teoria - fonte de informação segura - e prática - exercícios de fixação e avulsos para manter a prática constante - em uma só plataforma, onde o estudante é estimulado por meio de técnicas de gamificação a solucionar problemas lógicos que fortalecem a noção de algoritmos e percepção de padrões. |


## 3. Descrição do Usuário

### 3.1. Usuário

| Nome          | Descrição                                                                         | Responsabilidade                                                                                                                                                                                       |
|---------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Administrador | Pessoa que administra a plataforma de aprendizado da linguagem C                  | Acrescentar novos exercícios para os estudantes, acrescentar conteúdos para tornar o aprendizado mais completo e eficiente, verificar estudantes mal intencionados nos fóruns de dúvidas e afastá-los. |
| Estudante     | Pessoa que irá utilizar a plataforma para obter maior conhecimento na linguagem C | Visualizar conteúdos de aprendizado, responder exercícios, sanar dúvidas.                                                                                                                              |

### 3.2. Principais Necessidades Do Usuário

| Necessidade                                                           | Preocupações                                                   | Solução Proposta                                                                                                                                              | Solução Atual                                                                                                                   |
|-----------------------------------------------------------------------|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| Aprender a programar em C de forma interativa                         | Fixar o conhecimento adquirido sobre programação               | Junção de conteúdo teórico e prático em um mesmo ambiente                                                                                                     | Plataformas apenas com teoria ou apenas com prática e sem foco em uma só linguagem.                                             |
| Exercitar o raciocínio lógico para resolver exercícios de programação | Ajudar o entendimento de problemas de programação              | Obtenção de ajuda para entendimento do problema no próprio exercício ou em um fórum na própria plataforma                                                     | Obtenção de ajuda através de fóruns/sites de terceiros.                                                                         |
| Praticar de forma constante a programação em Linguagem C              | Oferecer um meio de motivar a prática constante de forma justa | Exercícios avulsos e outras atividades na plataforma, que valem pontos para uma competição saudável entre os estudantes, onde a única linguagem permitida é C | Competição entre os usuários de sites referentes a problemas de programação, que podem ser resolvidos em mais de uma linguagem. |

### 3.3. Ambiente do Usuário

<p align="justify">O <i>software</i> deve ser acessado a partir de um dispositivo conectado a internet, utilizando um navegador. A experiência do usuário deve ser similar em qualquer que seja o dispositivo, porém pode ser comprometida pela velocidade da internet.

### 3.4. Alternativas e Competição

#### 3.4.1. _Codecademy_

<p align="justify">É um site que possui uma plataforma interativa online e oferece aulas gratuitas de codificação em linguagens de programação. O serviço funciona de maneira que os usuários avancem nas lições, tendo contato com mais conceitos da linguagem progressivamente.

#### 3.4.2. _Hackerrank_

<p align="justify"><i>HackerRank</i> é uma empresa de tecnologia que se concentra em desafios de programação competitiva para consumidores e empresas. Possui uma comunidade com mais de um milhão de programadores. Os desafios de programação do <i>HackerRank</i> podem ser resolvidos em uma variedade de linguagens de programação (incluindo <i>Java, C ++, PHP, Python, SQL</i>).

#### 3.4.3. _Uri Online Judge_

<p align="justify">É uma plataforma que tem como finalidade a resolução de problemas e desafios em diferentes linguagens de programação, com formato competitivo. Além disso, existe um modo acadêmico, onde é possível que professores criem disciplinas e listas de exercícios para os alunos.

## 4. Envolvidos

| Nome                              | Descrição                            | Principais Responsabilidades                                              |
|-----------------------------------|--------------------------------------|---------------------------------------------------------------------------|
| Allan Jefrey Pereira Nobre        | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o <i>software</i>. |
| Hugo Alves dos Santos Barbosa     | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o <i>software</i>. |
| Igor Gabriel Marciano Evangelista | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o <i>software</i>. |
| João Paulo Nunes Soares           | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o <i>software</i>. |
| Kairon Velozo Brito               | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o <i>software</i>. |
| Roger da Silva Lenke              | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o <i>software</i>. |
| Ronyell Henrique dos Santos       | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o <i>software</i>. |
| Thiago Nogueira Freire            | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o <i>software</i>. |
| Maurício Serrano            | Orientador e Avaliador do Projeto e Produto. | Acompanhar, avaliar e orientar o desenvolvimento do projeto. |
| (<i>Coach</i>)            | Orientador do Projeto. | Acompanhar e orientar o desenvolvimento do projeto. |

## 5. Visão Geral do Produto

### 5.1. Pespectiva do Produto

<p align="justify">O sistema tem como objetivo proporcionar uma maneira interativa e simples do usuário aprender a lógica de programação e as estruturas da linguagem C de maneira gamificada, o que permite que esse aprendizado seja menos árduo e mais interessante.

### 5.2. Recursos do Produto

| Gerenciar perfil de usuário  | O recurso permitirá o cadastro do usuário através de dados como <i>e-mail</i> e senha. O usuário também terá a possibilidade de acessar a área restrita utilizando seus dados de acesso pessoais.                                                                                                                  |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Postar no fórum              | Possibilita a postagem de dúvidas sobre o conteúdo proposto na plataforma pelo usuário. O recurso proporciona uma maior interação entre os usuários da plataforma.                                                                                                                                      |
| Visualizar conteúdo          | Este recurso permite a visualização de conteúdos da plataforma pelo usuário cadastrado. Estes recursos poderão ser textos explicativos, imagens para auxílio à compreensão do conteúdo e vídeos relacionados com o tema.                                                                                  |
| Visualizar exercícios        | Através de recurso os usuários da plataforma poderão visualizar os exercícios relacionados ao tópico estudado.                                                                                                                                                                                          |
| Submeter exercícios          | A funcionalidade permitirá que os usuários submeta suas soluções aos exercícios propostos nos conteúdos. Além disso, o usuário poderá obter um <i>feedback</i> sobre a solução enviada.                                                                                                                        |
| Obter ajuda sobre exercícios | Com esse recurso o usuário poderá obter dicas sobre como solucionar exercícios, caso necessite.                                                                                                                                                                                                           |
| Obter <i>achievements</i>           | Este recurso está relacionado à proposta de gamificação. Esta funcionalidade permitirá que o usuário obtenha <i>achievements</i> levando em consideração o seu engajamento com o conteúdo plataforma. Os <i>achievements</i> poderão ser obtidos também pelo o tempo de participação e interação com outros usuários. |
| <i>Ranking</i> de Usuários          | Esta funcionalidade também está envolvida com a proposta de gamificação. Os usuários serão ranqueados levando em consideração os pontos obtidos durante a realização de diversas atividades disponíveis na plataforma, sejam elas teóricas ou práticas.                                                 |

### 5.3. Requisitos Não Funcionais

| Usabilidade     | A aplicação deve oferecer uma interface moderna e simples de ser utilizada, possibilitando uma boa experiência de uso ao usuário.                                  |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Confiabilidade  | A aplicação deve usufruir de boas práticas de segurança a fim de garantir a proteção de dados dos usuários e a frustração de possíveis ataques de mal-intencionados. |
| Desempenho      | A aplicação deve oferecer desempenho rápido e satisfatório em tarefas que envolvam <i>feedback</i> para o usuário.                                                        |
| Suportabilidade | A aplicação deve ser compatível com os navegadores mais utilizados no mercado, tais como: <i>Chrome, Firefox, Safari, Edge e Opera</i>.                                         |

## 6. Referências

### 6.1. URI Online Judge. Disponível em <[www.urionlinejudge.com.br](www.urionlinejudge.com.br)>. Acesso em: 18/03/2017.
### 6.2. Hackerrank. Disponível em <[https://www.hackerrank.com/aboutus](https://www.hackerrank.com/aboutus)>. Acesso em: 18/03/2017.
### 6.3. Codecademy. Disponível em <[https://www.codecademy.com/pt/about](https://www.codecademy.com/pt/about)>. Acesso em: 18/03/2017.