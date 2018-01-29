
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

    $ mkdir web-apps
    $ cd web-apps
    
### Go to projects folder
    cd django-blog
    
### Create virtualenv using Python3
    virtualenv -p python3 venv

### Active your virtual environment:    
    
    source venv/bin/activate
  
### To deactivate:

    deactivate

### Activate your virtuale environment
      source venv/bin/activate
  
### Check python on terminal
    python

