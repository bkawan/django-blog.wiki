
### 1. Install python 3 ( If your os is not Ubuntu 16.04 )
###### Ubuntu 16.04 ships with both Python 3 and Python 2 pre-installed
###### First update and upgrade local APT repository
     $ sudo apt-get update && sudo apt-get -y upgrade

###### Now Install python3 by following command
      $ sudo apt-get install python3

###### Check
      $ python3 -V



### 2. Install **pip** first

    $ sudo apt-get install python3-pip

###### Verify
     $ pip3 -V

### 3. Install Virtual Environment using pip3 
    $ sudo pip3 install virtualenv

###### Verify
    $ virtualenv --version

###### You have successfully installed virtualenv.

### 4. Install Django
###### Install Django within a virtualenv.
    $ mkdir web-apps
    $ cd web-apps
    
###### Inside web-apps Let's make virtual environment. Lets call it venv
      $ virtualenv venv

###### Activate Virtual Environment
      $ source venv/bin/activate

###### You will have similar looks  on terminal
      (venv) bkawan@ubuntu:$ 

###### Install Django
      (venv) bkawan@ubuntu:$ pip install django
###### Verify
      (venv) bkawan@ubuntu:$ django-admin --version

      Output
      2.0.1

###### To Deactivate Virtual Environment
      $ deactivate
