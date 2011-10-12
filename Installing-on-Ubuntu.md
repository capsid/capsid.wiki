These instructions are for Ubuntu 10.04+. You will need to make sure that your username is on the sudo authorized list located at ``/etc/sudoers``.

## Installing Python Modules
The recommended way of installing Python modules is through [pip](http://pypi.python.org/pypi/pip). To do that we will need to run the following commands:

Ubuntu 10.04:

    $ sudo apt-get install python python-dev
    $ sudo easy_install pip
    $ sudo pip install --upgrade pip

Ubuntu 10.10+:

    $ sudo apt-get install python python-dev python-pip
    $ sudo pip install --upgrade pip

After that we will need to install the dependencies of the modules we are going to use:
  
    $ sudo pip install numpy Cython

And finally we can install the pipeline's dependencies: 

    $ sudo pip install biopython pymongo pysam bx-python
