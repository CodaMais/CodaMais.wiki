**Número da Sprint**: 1

**Data de Início**: 25/03/2017

**Data de Término**: 07/04/2017

**Duração**: Duas semanas

**Pontos Planejados**: 56

**Pontos Adicionados**: 0

**Pontos Totais**: 56

-------
[1. Papéis](#1-papéis)

[2. Pareamento](#2-pareamento)

[3. Planejamento das Histórias](#3-planejamento-das-historias)

[4. Histórias da _Sprint_](#4-histórias-da-sprint)

-------

## 1. Papéis

![Remotos](https://raw.githubusercontent.com/wiki/CodaMais/CodaMais/images/sprint1_roles.png)

## 2. Paremento

![Remotos](https://raw.githubusercontent.com/wiki/CodaMais/CodaMais/images/sprint1_pairing_board.png)

## 3. Planejamento das Histórias  

Para podermos definir as histórias que seriam feitas na primeira _Sprint_, levantamos as _Tasks_ da maioria delas. Com isso temos uma visão mais geral da dependência entre elas e para essa _Sprint_ escolhemos histórias que futuramente poderiam travar o desenvolvimento de outras histórias, pois as outras funcionalidades seriam dependentes dessas, como fazer cadastro, realizar _Log in_, mostrar conteúdos e exercícios. Para pontuar as histórias supomos que cada ponto seria equivalente a aproximadamente duas horas de trabalho.  
  
Devido a nenhum integrante ter conhecimento da linguagem, o pareamento foi definido de forma aleatória, por meio de um sorteio. As histórias que cada dupla ficaria responsável também foi definida por sorteio, porém cada dupla ficou com histórias de um mesmo épico, como usuário, exercício ou conteúdo.

## 4. Histórias da _Sprint_

**US01** - Eu, como estudante, desejo criar uma conta para usufruir das funcionalidades do CodaMais.  

**_Tasks_**:  
- Criar página de registro, recebendo email, senha, nickname e nome.

- Validar os campos do registro.

- Criar estrutura no banco de dados.

- Verificar se o usuário já existe.

- Enviar confirmação de cadastro pelo email.

- Colocar imagem de perfil do usuário default.

**Pontos**: 5  
**Responsáveis**: Roger Lenke e João Paulo   

----------


**US04** - Eu, como estudante ou administrador, desejo realizar _login_ para acessar minha conta e utilizar as funcionalidades do site.  

**_Tasks_**:  
- Criar página de login.

- Verificar se a conta existe.

- Apresentar erro caso a conta não exista.

- Acessar página pós login (dashboard). 

- Criar estrutura para diferenciar o usuário administrador. 

- Verificar se o email foi confirmado.  

**Pontos**: 8  
**Responsáveis**: Roger Lenke e João Paulo  

----------


**US05** - Eu, como estudante ou administrador, desejo realizar _sign out_ para sair do site com segurança.  
  
**_Tasks_**:  
- Verificar se o usuário está logado.

- Encerrar sessão.

**Pontos**: 1    
**Responsáveis**: Roger Lenke e João Paulo   

----------


**US07** - Eu, como estudante ou administrador, desejo visualizar a página inicial do site antes de efetuar o login para obter informações sobre o site. 
 
**_Tasks_**:  
- Escolher template.

- Aplicar template.

- Adicionar informações referentes ao site. 

- Criar botões de _sign in_, _sign out_.

**Pontos**: 3   
**Responsáveis**: Hugo Alves e Kairon Velozo  

----------

**US08** - Eu, como administrador, desejo visualizar a página de administrador para poder gerenciar o site.  

**_Tasks_**:  
- Criar página de administrador.

- Escolher template.

- Aplicar template.

**Pontos**: 3   
**Responsáveis**: Hugo Alves e Kairon Velozo    

----------

**US15** - Eu, como estudante ou administrador, desejo visualizar conteúdos para poder adquirir conhecimento.  

**_Tasks_**:  
- Criar página sobre o conteúdo de programação. 

- Escolher template. 

- Aplicar template.

- Carregar os dados do conteúdo de programação do banco de dados. 

- Mostrar o conteúdo de programação na página.  

- Criar área dos exercícios sobre o conteúdo de programação. 

**Pontos**: 5  
**Responsáveis**: Allan Jefrey e Igor Gabriel  

----------

**US17** - Eu, como administrador, desejo adicionar novos conteúdos para que os usuários tenham mais informações disponíveis para o estudo.  

**_Tasks_**:  
- Criar página de adição de conteúdo de programação. 

- Linkar a página de adição com a página do administrador. 

- Criar estrutura de conteúdo de programação no banco de dados. 

- Adicionar conteúdo de programação no banco de dados.

**Pontos**: 8   
**Responsáveis**: Allan Jefrey e Igor Gabriel    

----------

**US32** - Eu, como estudante ou administrador, desejo visualizar todos os conteúdos disponíveis para poder vê-los de maneira organizada.  

**_Tasks_**:  
- Criar página para visualizar todos os conteúdos de programação. 

- Listar todos os conteúdos de programação. 

- Pegar todos os conteúdos de programação do banco de dados. 

- Linkar cada conteúdo de programação da lista com sua respectiva página. 

- Escolher template. 

- Aplicar template.

**Pontos**: 5  
**Responsáveis**: Allan Jefrey e Igor Gabriel  

----------

**US12** - Eu, como administrador, desejo adicionar um novo exercício para aumentar a  diversidade abordada pelos exercícios disponíveis na plataforma.  

**_Tasks_**:  
- Criar página de adição de exercício. 

- Linkar a página de adição com a página do administrador. 

- Criar estrutura de exercício no banco de dados. 

- Definir tipo do exercício em avulso ou sobre um conteúdo (e qual conteúdo relacionado a esse tipo de exercício). 
- Adicionar exercício no banco de dados.

- Adicionar casos de teste do exercício no banco de dados. 

**Pontos**: 5   
**Responsáveis**: Ronyell Henrique e Thiago Nogueira

----------

**US13** - Eu, como estudante ou administrador, desejo visualizar todos os exercícios para poder elaborar uma resposta e submetê-la no sistema.  

**_Tasks_**:  
- Criar página para visualizar todos exercícios. 

- Listar todos os exercícios. 

- Pegar todos os exercícios do banco de dados. 
- Linkar cada exercício da lista com sua respectiva página.

- Verificar se o exercício não é deprecated.  

**Pontos**: 5  
**Responsáveis**: Ronyell Henrique e Thiago Nogueira  

----------

**US29** - Eu, como estudante, desejo visualizar um exercício para poder respondê-lo.  

**_Tasks_**:  
- Criar página do exercício. 

- Carregar os dados do exercício do banco de dados. 

- Mostrar o exercício na página.  

- Criar área de feedback. 

- Criar caixa de texto para envio da resposta do exercício. 

- Verificar se o exercício não é deprecated. 

- Exibir pontuação ganha pelo exercício aceito.

**Pontos**: 8  
**Responsáveis**: Ronyell Henrique e Thiago Nogueira   

----------











