These instructions are for other versions of UNIX and Linux systems, including Ubuntu 10.04 to 11.04, and MacOSX 10.6+.

## Tested configurations:

- Ubuntu - 10.04
- Mac OS X - Snow Leopard (10.6)

In all cases, you will need a C compiler. Make sure you have ``gcc`` and its associated developer tools installed. 
Use the command:

    $ gcc --version

If this fails to print a version number:

### For Ubuntu 10.04+:

Install the developer tools:

    $ sudo apt-get install build-essential

### For Mac OS X:

- Install [Xcode](http://developer.apple.com/xcode/)

## Database
MongoDB should be [downloaded](http://www.mongodb.org/downloads) and installed. We recommend using the binary
distributions from [http://www.mongodb.org/](http://www.mongodb.org/) instead of any distributions 
provided by the operating system. 

### For Ubuntu 10.04+ (see: http://www.mongodb.org/display/DOCS/Ubuntu+and+Debian+packages):

    # **First, add the appropriate line to your /etc/apt/sources.list, see linked page above**
    $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
    $ sudo apt-get update
    $ sudo apt-get install mongodb-10gen

### For Mac OSX:

- Download the 64-bit binary package from [the MongoDB downloads list](http://www.mongodb.org/downloads)
- Follow the install instructions at: http://www.mongodb.org/display/DOCS/Quickstart+OS+X

## Java 6
CaPSID has been tested with both OpenJDK, Sun/Oracle Java, and the Mac OSX Java. 

### For Ubuntu 10.04+:

    $ sudo apt-get install openjdk-6-jre openjdk-6-jdk
    $ sudo update-java-alternatives -s java-6-openjdk

### For Mac OS X:

- Up to 10.6, Java is included with OSX
- In 10.7 (Lion), you will need to install Java:

    Go to Applications > Utilities > Java Preferences
    Open the Java Preferences
    If Java is not installed, you will be prompted to download and install

## Pipeline
CapSID requires Python 2.7, which may not be provided by your system. To check the installed version
of Python, use the command: 

    $ python -V
 
If you find you have Python 2.5, 2.6, or 3, you will need to install Python 2.7. We recommend using 
[pythonbrew](https://github.com/utahta/pythonbrew) to build a local Python, which is 
independent of the system. 

### For Ubuntu 10.04+ you will need to install several prerequisites before using ``pythonbrew``:

    $ sudo apt-get install zlib1g-dev
    $ sudo apt-get install curl

### Then, on all systems:

    $ curl -kL http://xrl.us/pythonbrewinstall | bash
    
And follow the instructions. You will need to edit your bash profile (``.bashrc`` on Ubuntu, and
``.bash_profile`` on OSX). Then close your terminal window and open a new one, so pick up the 
new settings. 
    
    $ pythonbrew install --force 2.7.2
    $ pythonbrew switch 2.7.2
    
On all systems, install the CaPSID dependencies (note: you should not use ``sudo``, as that will install
dependencies into the "system" Python rather than the one set up by ``pythonbrew``:

    $ easy_install numpy
    $ easy_install Cython
    $ easy_install anyjson
    $ easy_install biopython
    $ easy_install pymongo
    $ easy_install pysam
    $ easy_install bx-python
    $ easy_install mongokit

When complete, the CaPSID pipeline can be installed by the following command:

    $ easy_install capsid

(Yes, we would like to use pip to manage dependencies, and on some systems it will work fine. 
On others - e.g., Ubuntu 10.04 - it will fail. This process, while more verbose, will complete
installation of the dependencies.)