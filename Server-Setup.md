1 **Install Apache**
```
$ sudo apt-get install apache2 -y
$ sudo apt-get install apache2-threaded-dev python2.7-dev -y
```

2 **Install mod_wsgi**
```
$ sudo apt-get install libapache2-mod-wsgi python-dev
$ sudo a2enmod wsgi               // Enable mod_wsgi
$ sudo service apache2 restart    // Restart Apache
```

3 **Python and Virtualenvwrapper setup**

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