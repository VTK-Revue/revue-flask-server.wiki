# Installation guide
This guide will help you installing the revue-flask server. The guide is written for and tested with a clean installation of Ubuntu 14.04 LTS.

### 1. Install apache
If you just want to run the application localy you kan skip this step, otherwise: nstall apache 2.4.

``sudo apt-get install apache2``

### 2. Get the files

```Install git on your system```

`sudo apt-get install git-core`

Create your application source folder (ex: ~/projects/RevueFLaskServer) and clone the repository.

`mkdir PATH_TO_SOURCE`

`cd PATH_TO_SOURCE`

`mkdir application`

`cd application`

`git clone https://github.com/VTK-Revue/revue-flask-server.git .`

### 3. Install and configure Virtualenv
To keep your full system clear we use a virutal environment to install python and our dependencies. This results in a clean centralized installation of the python version we use. This way it is also possible to use different versions of python for different projects on the same system.

`sudo apt-get install python-virtualenv`

,setup the virtual environment

`cd PATH_TO_SOURCE`

`virtualenv venv`

Every time you want to run the application you have to activate the virtual environment. 

`PATH_TO_SOURCE/venv/bin/activate`

and install the required packages into the virtual environment.

`pip install -r PATH_TO_SOURCE/application/requirements.txt`


You can now run the application on your local system by running

`python PATH_TO_SOURCE/application/revue_dev.py`

You can view your application by browsing [http://127.0.0.1:5000/](http://127.0.0.1:5000/)

If you want to host the application on your netwerk, then proceed to step 4. Otherwise the installation is finished.

### 4. Setup apache
To run this application we need to install the WSGI module
    sudo apt-get install libapache2-mod-wsgi`
