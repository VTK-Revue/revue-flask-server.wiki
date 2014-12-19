# Installation guide

This guide will help you installing the revue-flask server. The guide is written for and tested with a clean installation of Ubuntu 14.04 LTS.

## 1. Getting the files

Install git on your system. On Ubuntu/Debian:

`sudo apt-get install git-core`

Create your application source folder (e.g. ~/projects/RevueFlaskServer) and clone the repository.

```
mkdir $PATH_TO_SOURCE
cd $PATH_TO_SOURCE
mkdir application
cd application
git clone https://github.com/VTK-Revue/revue-flask-server.git
```

## 2. Installing and configuring Virtualenv
To keep your current system unaffected we will use a virtual environment: a separate installation of python and our additional dependencies. This way it is also possible to use different versions of python for different projects on the same system.

```
sudo apt-get install python-virtualenv
cd PATH_TO_SOURC
virtualenv venv
```

Every time you want to work on the project you have to activate the virtual environment:

```
cd $PATH_TO_SOURCE
./venv/bin/activate
```

To get started, install all dependencies into the virtual environment:

`pip install -r PATH_TO_SOURCE/application/requirements.txt`

## 3. Running 

You can now run the application on your local system by running

`python PATH_TO_SOURCE/application/revue_dev.py`

You can view the server in action by opening [http://127.0.0.1:5000/](http://127.0.0.1:5000/) in your browser.

If you want to host the application on your network, proceed to step 4. Otherwise the installation is finished.

## 4. Installing Apache
If you just want to run the application locally you can skip this step.

On Ubuntu/Debian, install Apache from the official repositories:

`sudo apt-get install apache2`

## 5. Setting up Apache
To run a Python application in Apache we need to install the WSGI module:

`sudo apt-get install libapache2-mod-wsgi`

This module will read a *.wsgi file in your application directory and create a process to run it. Create a file application.wsgi in your application source directory (the directory that contains the application/ and venv/ directories). Paste to following text in it:

> import os, sys

> VIRTUALENV_DIR = '$PATH_TO_SOURCE/venv'

> PROJECT_DIR = '$PATH_TO_SOURCE/application'

> activate_this = os.path.join(VIRTUALENV_DIR, 'bin', 'activate_this.py')

> execfile(activate_this, dict(__file__=activate_this))

> sys.path.append(PROJECT_DIR)

> from revue_dev import app as application

Make sure you change the PATH_TO_SOURCE to the path of your source folder. Now we are going to setup the apache host. First we create a directory for the log files:

`mkdir log`

We will now create the Apache configuration file.

`cd /etc/apache2/sites-available`

Create a file called APPLICATION_NAME.conf (choose your own application name) and paste the following code into it:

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

Now enable your site:

`a2ensite APPLICATION_NAME.conf`

and restart Apache:

`service apache2 reload`

Finally, edit your hosts file (`/etc/hosts`) to redirect APPLICATION_NAME to your local host. Insert the following line:
> 127.0.0.1     APPLICATION_NAME

Now you can view the application by navigating your browser to APPLICATION_NAME.