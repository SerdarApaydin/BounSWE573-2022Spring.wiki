<em> Welcome to Serdar Apaydın's progression on SWE 573 lecture Wikipage! </em>

Progress on SWE 573 course, learning items, weekly work done, weekly efforts, project stages and research on topics will be added to this page.

## Git Version control system

Git control system is actually a project management system. Git tracks and records all the changes in a project and store the history of changes. Changes, decisions of changes, changes done by collaborators can be seen via Git control system. Therefore git is a useful tool for tracking projects' progress and recording their history. Since nothing is deleted in git system, it is easy to rewind some wrongly done project steps.

Git can be obtained via [Git for all platforms](https://git-scm.com/)


**Basic Commands**<br>

**Initialization and Cloning**<br>

In order to create a repository in git control system **git init** function command is used. **git clone** creates a copy of an existing repository. Clone of a repository involves every file in original repository. Also, creates a remote connection and calls it **origin** which refers the original repository.

    git init <directory>  : Creates a new git repository or convert an existing one.
    git clone <repo>      : Creates a clone of an existing repository. 
    
**Saving Changes**<br>

**git add** and **commit** commands are the fundamental commands in the git control system. Changes in working directory is added via **git add** command. Add command specifies the updates that will be changed in the next commit. **git commit** command makes the changes in the repository and record the changes with a unique ID. This ID is combination of content, author, date, log, and previous commitment.

    git add <directory>       : Add a file as it looks now to your next commit
    git commit -m <message>   : Commit your staged content as a new commit snapshot
    
**Branching**<br>

**Branch** is a seperate version of a main repository. Branches allow developers to work on different parts of the project and allow them to not affect the main branch while working on a specific part. After work is done on a specific part of the project, branch that is being working on can be merged with the main branch. **git merge** command is used for merging a new branch to main branch. In Git repository, there may be exist more than one branches and **git checkout** command is used for navigatimg between them.

    git branch                          : List all of the branches in your repo. 
    git branch <branch name>            : Add a <branch> argument to create a new branch with the name <branch name>.
    git checkout -b <branch name>       : Create and check out a new branch named <branch name>. 
    git checkout <branch name>          : Checkout an existing branch named <branch name>.
    git merge <branch name>             : Merge <branch name> into the current branch.
    


*****


## Wikidata and Wikidata API

**Wikidata**

Wikidata is an open source database which can be used by humans or machines. Wikidata data is maintained by editors and language options are very widely.  Wikidata records also databases' sources and connections. Anyone can be used Wikidata in their applications. 

Table below is taken from [Wioluşmakkidata introduction page](https://www.wikidata.org/wiki/Wikidata:Introduction). Wikidata repository is formed with **items** that has detailed characteristics, **property** and **value**. The table below shows the structure of an item in Wikidata. 

|Item	|Property	|Value|
|----------- 	|----------- 	|----------- |
|Q42	|P69	|Q691283|
|Douglas Adams	|educated at	|St John's College|

**Wikidata API**

## Python and Django

    
    python3 -m venv tutorial-env                                            : creating a virtual environment
    c:\...\project\myvenv\Scripts\activate.bat                              : activating the virtual environment
    (myvenv) C:\Users\...\project> django-admin.exe startproject mysite .   : creating a django project
    (myvenv) C:\Users\...\project> python manage.py runserver               : running site at server
    (myvenv) C:\Users\...\project> python manage.py startapp blog           : creating an application
    

**Django objects**

Django _**model**_ is an _**object**_ basicly. It is a special kind for django library and saved in _**database**_<br>
Objects are defined as _**class**_ word while functions are defined as _**def**_.

    class Post(models.Model): this line defines model (it is an object).
_**class**_ is a special keyword that indicates that defines an object.<br>
_**models.Model**_ indicates a Django Model, so Django knows that it should be saved in the database.

    models.CharField     : text with a limited number of characters
    models.TextField     : text without a limit
    models.DateTimeField : date and time
    models.ForeignKey    : link to another model

    python manage.py makemigrations blog
    python manage.py migrate blog

**Django Admin**

Creating a super user
    python manage.py createsuperuser

## Docker

Download and Install: https://docs.docker.com/desktop/windows/install/

Manual Installation of WSL2: https://docs.microsoft.com/en-us/windows/wsl/install-manual

![image](https://user-images.githubusercontent.com/100719207/162576980-6f5c6c77-c0cd-46aa-a1e7-a345069ce24c.png)

**Main Commands**

Docker command source: https://docs.docker.com/engine/reference/run/

* docker ps : list running containers
* docker run : starts new container with a command
* docker stop <Container ID>: stops the container with id
* docker start <Container ID>: starts stopped container with id
* docker ps -a : list running and stopped containers (like history of docker containers)
* docker pull <image name>: download and install image with a command
* docker run -p6000:6379 <image name> : binds a host port to container port (First host port, second container port)
* docker images : show locally installed images
* --name <name> : can give container name

**Debugging session**

* docker logs <Container ID>: logs of container
* docker exec -it <container id> /bin/bash : create a new Bash session in the container 

**Other commands**

* docker build --tag django-project .
* docker run -p 8000:8000 django-project 

**Docker-compose**

* docker-compose build
* docker-compose run -rm app django-admin startproject <projectname> . : creates a django project in docker container
* docker-compose up : start container



## Resources
[github cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf)<br>
[git tutorial](https://www.atlassian.com/git/tutorials/syncing)<br>
[Git For Ages 4 And Up](https://www.youtube.com/watch?v=1ffBJ4sVUb4)<br>
[Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)<br>
[Wikidata Introduction](https://www.wikidata.org/wiki/Wikidata:Introduction)<br>
