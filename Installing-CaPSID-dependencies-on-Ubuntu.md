These instructions are for Ubuntu 10.04+. You will need to make sure that your username is on the sudo authorized list located at `/etc/sudoers`.

## Database
MongoDB should be installed using the following set of instructions (see also [mongodb installation](http://www.mongodb.org/display/DOCS/Ubuntu+and+Debian+packages):
          
          First add the 10gen GPG key:
          $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10

          Then, if you're on a Debianoid with SysV style init scripts (e.g., Debian Lenny or older Ubuntus), add this line verbatim to your /etc/apt/sources.list
          $ deb http://downloads-distro.mongodb.org/repo/debian-sysvinit dist 10gen

          If you're on a Debianoid with Upstart (e.g., recent Ubuntus), use this line in your sources.list:
          $  deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen

          GPG Key - The public gpg key used for signing these packages follows. It should be possible to import the key into apt's public keyring with a command like this:
          $ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
         
          In order to complete the installation of the packages, you need to update the sources and then install the desired package 

          $ sudo apt-get update 
          $ sudo apt-get install mongodb-10gen


## Web Application
### Installing Java on Ubuntu

**CaPSID** can be used with OpenJDK or Oracle VM. OpenJDK can be installed on Ubuntu using its package manager. Installing Oracle JVM requires that it be downloaded directly from Oracle's site and installed as per their instructons: http://www.oracle.com/technetwork/java/javase/downloads/index.html

Installing OpenJDK Java package:

    $ sudo apt-get update
    $ sudo apt-get install openjdk-6-jre openjdk-6-jdk
    $ sudo update-java-alternatives -s java-6-openjdk

Make sure you version of Java is at least *1.6.0_20*:

    $ java -version
    java version "1.6.0_20"
    OpenJDK Runtime Environment (IcedTea6 1.9.10) (6b20-1.9.10-0ubuntu1~10.10.2)
    OpenJDK 64-Bit Server VM (build 19.0-b09, mixed mode)

Add `JAVA_HOME=/usr/lib/jvm/java-6-openjdk` to `/etc/environment`.
    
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