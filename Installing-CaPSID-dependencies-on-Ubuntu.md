These instructions are for Ubuntu 10.04+. You will need to make sure that your username is on the sudo authorized list located at `/etc/sudoers`.

## Database
MongoDB can be either be [downloaded](http://www.mongodb.org/downloads) or installed using the [Ubuntu package manager](http://www.mongodb.org/display/DOCS/Ubuntu+and+Debian+packages).  

## Web Application
### Installing Oracle Java on Ubuntu

Java can be downloaded directly from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) or adding repository source for Java on Ubuntu 10.04/10.10:

    $ sudo add-apt-repository "deb http://archive.canonical.com/ lucid partner"

Adding repository source for Java on Ubuntu 11.04/11.10:

    $ sudo add-apt-repository "deb http://archive.canonical.com/ natty partner"

Installing Oracle Java package:

    $ sudo apt-get update
    $ sudo apt-get install sun-java6-jre sun-java6-bin sun-java6-jdk sun-java6-plugin sun-java6-fonts
    $ sudo update-java-alternatives -s java-6-sun

Make sure you version of Java is at least *1.6.0_26*:

    $ java -version
    java version "1.6.0_26"
    Java(TM) SE Runtime Environment (build 1.6.0_26-b03)
    Java HotSpot(TM) 64-Bit Server VM (build 20.1-b02, mixed mode)

Add `JAVA_HOME=/usr/lib/jvm/java-6-sun` to `/etc/environment`.
    
You may need to source the file or restart before it will work:
    
    $ source /etc/environment

### Installing a Java Web Server *(Optional)*

If you do not wish to run **CaPSID** using its embedded web server, you will need to install your own. One of the following is recommend:  

 - [Jetty][] - `$ sudo apt-get install jetty`
 - [Tomcat][] - `$ sudo apt-get install tomcat6`

[Jetty]: http://www.eclipse.org/jetty/
[Tomcat]: http://tomcat.apache.org/

## Pipeline

The recommended way of installing the **CaPSID** pipeline is using [pip](http://www.pip-installer.org/en/latest/index.html), which will take care of the dependencies automatically. 

Installing Python and Pip on Ubuntu 10.04:

    $ sudo apt-get install python python-dev zlib1g-dev
    $ sudo apt-get install python-setuptools
    $ sudo easy_install pip
    $ sudo pip install pip -U

Installing Python and Pip on Ubuntu 10.10+:

    $ sudo apt-get install python python-dev python-pip
    $ sudo pip install pip -U

### Installing Python Modules *(Optional)*
If you wish to install the pipeline dependencies on their own before the pipeline, you can do so using the following commands:

    $ sudo pip install numpy Cython anyjson -U
    $ sudo pip install biopython pymongo pysam bx-python mongokit -U

### Installing Picard *(Optional)*
[Picard][] is a  Java-based command-line program that **CaPSID** uses to convert SAM files into collapsed BAM files. This functionally is not needed for the main pipeline, but may be useful to some users.

[Picard]: http://picard.sourceforge.net/

[Download the latest version](http://sourceforge.net/projects/picard/files/latest/download?source=files) of Picard and extract the zip file. This can be done on the command line with the following commands:

    $ wget http://sourceforge.net/projects/picard/files/latest/download?source=files -O picard-tools.zip
    $ unzip picard-tools.zip

Add `PICARD_HOME=/PATH_TO/picard-tools` to `/etc/environment`.
    
You may need to source the file or restart before it will work:
    
    $ source /etc/environment

For more information on Picard, see their [wiki](http://sourceforge.net/apps/mediawiki/picard/).