### Revision History

| Date      | Version | Description     | Author   |
|:---------:|:------:|:-------------:|:-------:|
|18/03/2017 |  1.0   | Tools and Policies| Ronyell |
|18/03/2017 |  2.0   | Introduction| Roger Lenke |

-----
  
[1. Introduction](#1-introduction)  
[2. Tools](#2-Tools)  
[3. Policies](#3-policies)  
[4. Environment Setting](#4-environment-setting)

-----

## 1. Introduction

<p align="justify">The purpose of this document is to define the tools used for system development, as well as configuration management procedures of software.

## 2. Tools

| Tool | Version | Description     |
|:---------:|:------:|:-------------:|
| _Python_ |  3.5.2  | Programming language used as the basis of the project | 
| _Django_ |  1.10.6  | Framework used for web application development | 
| _GitHub_ |   -  | Cloud versioning system | 
| _Travis CI_ |  -   | Continuous Integration Service connected to the repository | 
| _Code Climate_ |  -   | Service quality analysis of code and reports related to code coverage | 
| _Drive_ |  -   | File sharing | 
| _Atom_ |  1.11.2   | Text editor | 
| _ZenHub_ |  -   | Tool for controlling and distributing issues/stories/epics | 
| _Hangouts_ |  -   | Videoconference communication | 
| _Telegram_ |  -   | Communication by messages | 

## 3. Policies

### 3.1 Commits policy

<p align="justify">Commits must be atomic, representing a feature or part of it. The message should describe what has been produced succinctly, summarized and in English respecting the following pattern: <b>< Text with the first letter of the sentence upper case, verb ending in ing, ending with end point. ></b>.
Example: “<i>Adding makefile.</i>”

### 3.2 Branches policy

<p align="justify">There will be <b>only one repository</b> with a master branch and a development branch <b> (devel)</b>. It will be necessary to create auxiliary branches for the development of each user history or technical history, these will be branching devel. The developer will not be allowed to committe in branches devel or master, if this happens the commit will be deleted and the branch will return to its last stable version.
Upon completion of the feature, responsible developers should merge the contents of the helper branch in which the functionality was developed with the devel branch. This task must be performed with the <i>merge</i> command. The functionality should be integrated into the master through <i>pull request</i>, where the quality of the code will be analyzed.

Auxiliary branches should be created from the following pattern: <b>US<Number of <i>User story</i>>-<Description (in English)> or TS<Number of <i>Technical story</i>>-<Description (in English)></b>. Where US stands for user stories and TS technical stories.
Examples: “US01-<i>Login</i>”, “TS01-<i>RestructureDatabase</i>”

### 3.3 Code Approval Policy

<p align="justify">The code will be approved if it is functional and follows all the specifications of the style sheet with the application of programming techniques, such as: indentation, presence of <i>loggings</i>, comments, in other words, the use of defensive programming . In addition, the code must contain a minimum test coverage determined by the team.
The <i>sprint</i> <i>Scrum master</i>* concerned shall review the present code in each <i>pull request</i>. If you do not obey the rules and do not explain why you did not use one of the specifications the <i>Scrum master</i> <b>shall refuse the <i>pull request</i></b> of <i>branch master</i> and come back to <i> branch devel</i> to the last stable version.

*All team members can also, and should, revise the code.

## 4. Environment Setting  

To set up correctly follow the steps below straight into your terminal:  
**OBS:** Configurations accomplished in linux 64 bits.  

**Step 1**  
Check if you already have python in your machine.  
      ``$ python3 --version``  

**Step 2**  
If you do not, execute:  
**Ubuntu**  
      ``$ sudo apt-get install python3.4``  

Done it, now is necessary install the virtual environment (**virtualenv**).  

**Step 3**  
Check if you already have virtualenv:  
	``$ virtualenv --version``  
	
**Step 4**  
If you do not have an installed version, execute:  
	``$ sudo apt-get install python-virtualenv``  

Done, with virtualenv installed we can continue.  

**Step 5**  
Create a folder(any name):  
	``$ mkdir tec_prog``  
Acessess this folder:  
	``$ cd tec_prog``  
And here we will create the virtual environment called virtual(any name), type it:  
	``python3 -m venv virtual``  

**Step 6**  
Done it, Realize that we will have a new directory called virtual.  
Let's start your execution through:  
	``$ source virtual/bin/activate``  

To finish this step, your terminal should look something like this:  
	``(virtual) ~/my_django $``  

**Step 7**  
Now inside virtualenv just install Django:  
	``(virtual) ~$ pip install django``  

OBS.: If you do not have the pip installed on your machine, run the command:  
        ``apt-get install python-pip``  

And to have the most recent version, execute:   
        ``pip install -U pip``
or 
        ``pip install --upgrade pip`` 
 
Ready! Your Django development environment is configured.    

**Exiting from the virtual environment**  
If you need to exit the virtual environment (to create another environment for example) using virtualenvwrapper, you only need to use the following command:  
        ``(ambvirtual) ~$ deactivate``  

Then your terminal will have the following template:  
         ``~$``