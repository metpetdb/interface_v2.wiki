## 1. **Install Apache**
```
$ sudo apt-get install apache2 -y
$ sudo apt-get install apache2-threaded-dev python2.7-dev -y
```

## 2. **Install mod_wsgi**
```
$ sudo apt-get install libapache2-mod-wsgi python-dev
$ sudo a2enmod wsgi               // Enable mod_wsgi
$ sudo service apache2 restart    // Restart Apache
```

## 3. **Python and Virtualenvwrapper setup**
Virtualenv is probably what you want to use during development. What problem does virtualenv solve? If you want to use Python for other projects besides Flask-based web applications. it is very likely that you will be working with different versions of Python itself, or different versions of Python libraries. Quite often, libraries break backwards compatibility, and it’s unlikely that any serious application will have zero dependencies. So we create virtual environment to keep different project environments isolated if two or more of your projects have conflicting dependencies.

Python comes with Ubuntu 14.04, so if you're using it, there's no need to install Python.
```
// Install Python (if needed) and some required packages
$ sudo apt-get install python2.7
$ sudo apt-get install python-dev libpq-dev libxml2-dev libproj-dev libgeos-dev libgdal-dev -y
$ wget -c https://bootstrap.pypa.io/get-pip.py && sudo python get-pip.py
// Install virtualenv
$ sudo pip install virtualenvwrapper
// Check if virtualenvwrapper.sh and virtualenvwrapper_lazy.sh exist
$ which virtualenvwrapper.sh
/usr/local/bin/virtualenvwrapper.sh
$ which virtualenvwrapper_lazy.sh
/usr/local/bin/virtualenvwrapper_lazy.sh
// Create a directory for the virtual environments
$ mkdir ~/.virtualenvs
```
Next, add the following two lines to the end of your ~/.bashrc file.
```
export WORKON_HOME=$HOME/.virtualenvs
source /usr/local/bin/virtualenvwrapper_lazy.sh
```
**Starting a new virtual environment**

Virtualenvwrapper provides some nice commands we can use to play around with the environments.  To create a new virtual environment:
```
$ mkvirtualenv metpetdb
New python executable in metpetdb/bin/python
Installing setuptools, pip...done.
```
As you might notice, the command prompt now contains the environment name before your username:
```
**(metpetdb)**user@xxxx:~$ python --version
Python 2.7.6
```
To deactivate and exit the virtual environment, run
```
$ deactivate
```
The next time you start work again, reactivate the virtual environment by running
```
$ workon environment_name
```
Other commands:

* Remove your current virtual environment: `$ rmvirtualenv environment_name`
* Show a list of environments: `$ workon`

## 4. Setting up the MetPetDB interface
If you have created a virtual environment for MetpetDB interface and you have not yet fooled around with its setting and packages, start the virtual environment: `$ workon environment_name`

If you are not sure, create a new clean virtual environment:
```
# Deleting the previous virtual env is optional
# $ rmvirtualenv environment_name #(env name was "metpetdb" if you strictly follow the instruction)

$ mkvirtualenv metpetdb
$ workon metpetdb
```
Create a directory for the project:
```
$ mkdir metpetdb
$ cd metpetdb
```
Under metpetdb directory, where place the secret “app_variables.env” file that points to the API server, containing:
```
API_HOST=<api-host-location> (e.g http://54.164.222.32)
SECRET_KEY=qqqqqqqqqqjjhuk8jl9l99l9l;;0o0o;0'0'
```
Clone the interface code from GitHub:
```
$ sudo apt-get install git -y && git clone https://github.com/metpetdb/interface_v2.git
```
Install required dependencies for the interface:
```
$ cd metpetdb_interface
$ pip install -r requirements_new_ubuntu_14.04.txt
```
If you get an error when accessing edit/add samples/subsamples/chemical analyses, install the latest version of the requirements:
```
$ pip install requests
```
Finally, run app.py to test if the interface has been set up properly:
```
$ python app.py
```
Visit `http://127.0.0.1:5000/` or `localhost:5000/` to view the project.

## 5. Configuring Apache to Serve the Application
We are still in the virtual environment; deactivate and exit it as mentioned above.  Next, configure and enable the default or a new virtual host by appending the following lines to the virtual host's .conf file (`/etc/apache2/sites-available/000-default.conf`), making sure to change `ServerName` to your domain or cloud server's IP address:
```
<VirtualHost *:80>
    #ServerName metpetdb.rpi.edu    #optional
    ServerAdmin webmaster@localhost #change this

    WSGIScriptAlias / /home/ubuntu/metpetdb/metpetdb.wsgi

    <Directory /home/ubuntu/metpetdb/>
            Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    LogLevel warn
    CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```
<to be continued>