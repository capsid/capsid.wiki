These instructions are for Ubuntu 10.04+. You will need to make sure that your username is on the sudo authorized list located at ``/etc/sudoers``.

## Installing Python Modules
The recommended way of installing CaPSID is using [pip](http://pypi.python.org/pypi/pip), which will take care of the dependencies automatically. If you cannot use pip, **CaPSID** dependencies can be installed using *easy_install* or from their sources.

Ubuntu 10.04:

    $ sudo apt-get install python python-dev
    $ sudo easy_install pip
    $ sudo pip install pip -U

Ubuntu 10.10+:

    $ sudo apt-get install python python-dev python-pip
    $ sudo pip install pip -U

After that we will need to install the dependencies of the modules we are going to use:
  
    $ sudo pip install numpy Cython -U

And finally we can install the pipeline's dependencies: 

    $ sudo pip install biopython pymongo pysam bx-python -U

### Manual Installation of Python Packages
If a package fails to install through pip it can be installed using its source files and setup.py:

    Installing bx-python
    $ wget http://pypi.python.org/packages/source/b/bx-python/bx-python-0.6.0.tar.gz
    $ tar -xvf bx-python-0.6.0.tar.gz 
    $ cd bx-python-0.6.0
    $ sudo python setup.py install
