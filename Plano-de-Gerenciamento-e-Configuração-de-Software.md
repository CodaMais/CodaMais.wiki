# Configuração de Ambiente  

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
	``(virtual) ~/meu_django $``  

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
