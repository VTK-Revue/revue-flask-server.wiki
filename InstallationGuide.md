# Installation using PyCharm Professional Edition on Host OS and Ubuntu Server in VirtualBox

## Setup Virtual Machine
Create VirtualBox VM with Ubuntu Server 64bit
In the Ubuntu Server Setup, only select 'openSSH server' when asked which packages should be installed.

Add a Host-only network adapter:
VM Settings -> Network -> Adapter 2: Host-only adapter
In VM: /etc/network/interfaces
	Add lines (sudo):
		autho eth1
		iface eth1 inet dhcp
sudo ifup eth1
Note IP of VM (ifconfig, interface eth1)
	Something like: 192.168.56.102
	
Host /etc/hosts (C:\Windows\System32\drivers\etc\hosts on Windows)
	add line as root: 
		192.168.56.102	revue-dev

You can now SSH from your host to the VM using:
	ssh <username>@revue-dev
	This way, it's easier to use the clipboard etc.

## Setup Database
sudo apt-get update
sudo apt-get install postgresql
sudo apt-get install phppgadmin

/etc/apache2/conf.d/phppgadmin
	uncomment line: "allow from all"
copy file /etc/apache2/conf.d/phppgadmin to /etc/apache2/conf-available/phppgadmin.conf
sudo a2enconf phppgadmin
sudo service apache2 reload
sudo -u postgres createuser --superuser $USER
sudo -u posgres psql
	\password <username>
	**password**
	**password once more**
	\q

browse to revue-dev/phppgadmin
Log in with the credentials you just entered
	Create a database (e.g. 'revue-dev')
	In this database create the schemas (alembic can't do this on its own)
		At the time of writing, you need 'content' and 'general'
	
## Setup working environment
sudo apt-get install git
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
Copy the content of ~/.ssh/id_rsa.pub to https://github.com/settings/ssh
git clone git@github.com:VTK-Revue/revue-flask-server.git 

sudo apt-get install python3 libpq-dev python3-pip
sudo apt-get install virtualenvwrapper
export WORKON_HOME=~/venvs
mkdir -p $WORKON_HOME
mkvirtualenv -a ./revue-flask-server --python /usr/bin/python3 revue-flask-server
Add to ~/venvs/revue-flask-server/bin/postactivate:
	export SECRET_KEY='<sercret_key>'
	export DATABASE_URL='postgresql://<database_user>:<database_user_password>@localhost/<database_name>'
	export APP_SETTINGS="config.<config_settings_class>
		secret_key s a secret key used to provide a unique salt for hash functions.
		database_user is the database user you created (in this tutorial the linux username)
		database_user_password is the password you gave this database user
		database_name is the name of the database you created in phppgadmin
		You can leave config_settings_class at DevelopmentConfig for now.
		

mkdir ~/RevueFlaskServer

## Configure PyCharm on Host OS
PyCharm (professional)
PyCharm new Empty Project
PyCharm Tools -> Deployment -> Configuration
	Add server (SFTP)
		SFTP Host: hostname you used in /etc/hosts file (revue-dev)
		username, password
		set root path to /home/<username>
		Mappings: 
			local path = project folder
			deployment path: /revue-flask-server
			Use this server as default!
PyCharm Tools -> Deployment -> Options
	Always upload changed files automatically to default server
	upload external changes
	compare timestamp & size when uploading over newer file
	notify about remote changes
Right click on root folder: Deployment -> Download
PyCharm project settings -> Project: revue-flask-server -> Project Interpreter
	Settings: Add remote
	host: revue-dev
	username, password
	python interpreter path: /home/<username>/venvs/revue-flask-server/bin/python
Upon opening a source file, install requirements

## Create tables
In the VM:	
every time: workon revue-flask-server
python manage.py db upgrade