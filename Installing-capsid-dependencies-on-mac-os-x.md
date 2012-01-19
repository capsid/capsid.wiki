These instructions are for Mac OS X 10.6+ and will require you to install either [Homebrew](http://mxcl.github.com/homebrew/) or [MacPorts](http://www.macports.org/). This guide will assume you are using *Homebrew*:

    $ ruby -e "$(curl -fsS http://gist.github.com/raw/323731/install_homebrew.rb)"

## Database
MongoDB can be either be [downloaded](http://www.mongodb.org/downloads) or installed using *Homebrew*:

    $ brew install mongodb

## Pipeline

The recommended way of installing the **CaPSID** pipeline is using [pip](http://www.pip-installer.org/en/latest/index.html), which will take care of the dependencies automatically. 

[Installing Python and Pip on Mac OS X](http://readthedocs.org/docs/clint/en/latest/installation.html):

    $ sudo brew install python --framework
    $ echo 'EXPORT PATH=/usr/local/Cellar/python2.7/bin:$PATH' >> .profile
    $ brew install pip

### Installing Python Modules *(Optional)*
If you wish to install the pipeline dependencies on their own before the pipeline, you can do so using the following commands:

    $ sudo pip install numpy Cython anyjson -U
    $ sudo pip install biopython pymongo pysam bx-python mongokit -U



