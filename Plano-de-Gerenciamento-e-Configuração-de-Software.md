### Histórico de Revisões

| Data      | Versão | Descrição     | Autor   |
|:---------:|:------:|:-------------:|:-------:|
|18/03/2017 |  1.0   | Ferramentas e Políticas| Ronyell |
|18/03/2017 |  2.0   | Introdução| Roger Lenke |

-----
  
[1. Introdução](#1-introdução)  
[2. Ferramentas](#2-ferramentas)  
[3. Políticas](#3-políticas)  
[4. Configuração de Ambiente](#4-configuração-de-ambiente)

-----

## 1. Introdução

<p align="justify">O objetivo deste documento é definir as ferramentas utilizadas para o desenvolvimento do sistema, assim como os procedimentos de gerência de configuração de <i>software</i>.

## 2. Ferramentas

| Ferramenta | Versão | Descrição     |
|:---------:|:------:|:-------------:|
| _Python_ |  3.5.2  | Linguagem de programação utilizada como base do projeto | 
| _Django_ |  1.10.6  | _Framework_ para o desenvolvimento de aplicações _web_ | 
| _GitHub_ |   -  | Sistema de versionamento em nuvem | 
| _Travis CI_ |  -   | Serviço de Integração Contínua conectado ao repositório | 
| _Code Climate_ |  -   | Serviço de análise de qualidade do código  e relatórios relacionados a cobertura do código | 
| _Drive_ |  -   | Compartilhamento de arquivos | 
| _Atom_ |  1.11.2   | Editor de texto | 
| _ZenHub_ |  -   | Ferramenta para controle e distribuição de _issues_/histórias/épicos | 
| _Hangouts_ |  -   | Comunicação por videoconferência | 
| _Telegram_ |  -   | Comunicação via mensagens | 

## 3. Políticas

### 3.1 Política de _Commits_

<p align="justify">Os <i>commits</i> devem ser atômicos, representando uma funcionalidade ou parte dela. A mensagem deve descrever o que foi produzido de forma sucinta, resumida e em inglês respeitando o seguinte padrão: <b><Texto com a primeira letra da frase maiúscula, verbo no gerúndio, terminando com ponto final.></b> .
Exemplo: “<i>Adding makefile.</i>”

### 3.2 Política de _Branches_

<p align="justify">Haverá <b>dois repositórios</b>, um <b>oficial</b> e o outro de <b>desenvolvimento</b>. As features serão desenvolvidas no repositório de desenvolvimento. Será necessária a criação de <i>branches</i> auxiliares para o desenvolvimento de cada história de usuário ou história técnica. Não será permitido que o desenvolvedor “<i>commite</i>” na <i>branch</i> principal, caso isso ocorra o <i>commit</i> será excluído e a <i>branch</i> voltará a sua última versão mais estável. 
Após o término da funcionalidade, os desenvolvedores responsáveis deverão mesclar o conteúdo da <i>branch</i> auxiliar na qual a funcionalidade foi desenvolvida com a <i>branch</i> principal, a master do próprio repositório de desenvolvimento. Essa tarefa deve ser realizada com o comando  <i>merge</i>. A funcionalidade deverá ser integrada ao repositório oficial através do <i>pull request</i>, onde o qualidade do código será analisada.

As <i>branches</i> auxiliares deverão ser criadas a partir do padrão a seguir: <b>US<Número da <i>User story</i>>-<Descrição (em inglês)> ou TS<Número da <i>Technical story</i>>-<Descrição (em inglês)></b>. Onde US representa as histórias de usuário e TS histórias técnicas. 
Exemplos: “US01-<i>Login</i>”, “TS01-<i>RestructureDatabase</i>”

### 3.3 Política de Aprovação do Código

<p align="justify">O código será aprovado caso seja funcional e siga todas as especificações da folha de estilo com a aplicação das técnicas de programação, tais como: indentação, presença de <i>loggings</i>, comentários, ou seja, o uso de programação defensiva. Além disso o código deverá conter uma cobertura de testes mínima determinada pelo time.
O <i>Scrum master</i>* da <i>sprint</i> em questão deverá revisar o código presente em cada <i>pull request</i>. Caso não obedeça às regras e não seja explicado o não uso de uma das especificações estabelecidas acima o <i>Scrum master</i> <b>deverá recusar o <i>pull request</i></b> ao repositório oficial e voltar a <i>branch master</i> do repositório de desenvolvimento para a última versão estável.

*Todos os integrantes do time também podem, e devem, revisar o código.

## 4. Configuração de Ambiente  

Para configurar corretamente siga os passos abaixo direto no seu terminal:  
**OBS:** Configuração realizada em linux 64 bits.  

**Passo 1**  
Verifique se possui python em sua máquina.  
      ``$ python3 --version``  

**Passo 2**  
Caso não tenha, execute:  
**Ubuntu**  
      ``$ sudo apt-get install python3.4``  

Feito isso, vamos agora instalar o ambiente virtual (**virtualenv**).  

**Passo 3**  
Verificar se possui virtualenv:  
	``$ virtualenv --version``  
	
**Passo 4**  
Caso não possua uma versão instalada, execute:  
	``$ sudo apt-get install python-virtualenv``  

Pronto, com o virtualenv instalado podemos continuar.  

**Passo 5**  
Crie um diretório(qualquer nome):  
	``$ mkdir tec_prog``  
Acesse o diretório:  
	``$ cd tec_prog``  
E aqui vamos criar o ambiente virutal chamado virtual(qualquer nome), digite:  
	``python3 -m venv virtual``  

**Passo 6**  
Feito isso, perceba que teremos um novo diretório chamado virtual.  
Vamos iniciar sua execução através de:  
	``$ source virtual/bin/activate``  

Para finalizar essa etapa, seu terminal deve-se parecer com algo assim:  
	``(virtual) ~/meu_django $``  

   <i>  **Passo 6.1 (Opcional)**</i>  
<i>Para facilitar a ativação do ambiente virtual, também é possível instalar o virtualenvwrapper, utilizando o seguinte comando:</i>  
        ``$ sudo apt-get install virtualenvwrapper``  

<i>Após isso, é possível ativar o ambiente virtual utilizando apenas o seguinte comando:</i>  
        ``$ workon ambvirtual``  

Assim como no outro método, ao final, seu terminal deve-se parecer com algo assim:  
	``(virtual) ~/tec_prog $``  

**Passo 7**  
Agora dentro da virtualenv basta instalar o Django:  
	``(virtual) ~$ pip install django``  

OBS.: caso não possua o pip instalado em sua máquina, execute o comando:  
        ``apt-get install python-pip``  

E para ter a versão mais recente, execute:   
        ``pip install -U pip``
ou 
        ``pip install --upgrade pip`` 
 
Pronto! Seu ambiente para desenvolvimento Django está configurado.    

**Saindo do ambiente virtual**  
Caso você precise sair do ambiente virtual (para criar um outro ambiente por exemplo), utilizando o virtualenvwrapper, você só precisa utilizar o seguinte comando:  
        ``(ambvirtual) ~$ deactivate``  

Em seguida, seu terminal terá o seguinte modelo:  
         ``~$``
