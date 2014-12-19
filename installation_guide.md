# Installation guide
This guide will help you installing the revue-flask server. The guide is written for and tested with a clean installation of Ubuntu 14.04 LTS.

### 1. Install apache
If you just want to run the application localy you kan skip this step, otherwise: nstall apache 2.4.

`sudo apt-get install apache2`

### 2. Get the files

`Install git on your system`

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
`sudo apt-get install libapache2-mod-wsgi`

This module will read a .wsgi file in your application an create a proces to run it. Create a file application.wsgi in your application source folder (in the same directory as your application and venv folder). Paste to following text in it:
> import os, sys

> VIRTUALENV_DIR = 'PATH_TO_SOURCE/venv'

> PROJECT_DIR = 'PATH_TO_SOURCE/application'

> activate_this = os.path.join(VIRTUALENV_DIR, 'bin', 'activate_this.py')

> execfile(activate_this, dict(__file__=activate_this))

> sys.path.append(PROJECT_DIR)

> from revue_dev import app as application

Make sure you change the PATH_TO_SOURCE to the path of your source folder. Now we are going to setup the apache host. First we create a directory for the log files.
`mkdir log`

Now we will create the apache host file in the right directory.
`cd /etc/apache2/sites-available`
Now create a file called APPLICATION_NAME.conf (choose your own applicationname) and past the next code into it
> \<VirtualHost *:80>

>   ServerName APPLICATION_NAME

>   WSGIDaemonProcess APPLICATION_NAME user=www-data group=www-data threads=5

>   WSGIScriptAlias / PATH_TO_SOURCE/application.wsgi

>   WSGIScriptReloading On

>   \<Directory PATH_TO_SOURCE/application>

>     WSGIProcessGroup revue_dev

>     WSGIApplicationGroup %{GLOBAL}

>     Order deny,allow

>     Allow from all

>   \</Directory>

>   LogLevel warn

>   ErrorLog PATH_TO_SOURCE/log/error.log

>   CustomLog PATH_TO_SOURCE/log/access.log combined

> \</VirtualHost>

Now enable your site and reload apache
`a2ensite APPLICATION_NAME.conf`

`service apache2 reload`

Finaly edit your host file (/etc/hosts)to redirect APPLICATION_NAME to your local host. Add the following line to it
> 127.0.0.1     APPLICATION_NAME

Now you can view the application by browsing APPLICATION_NAME.