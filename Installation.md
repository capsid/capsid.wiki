To install and run **CaPSID** you will need to download the pipeline and the web application. 

The web application archives are released in the format capsid-webapp-X.Y.Z.war, where X.Y.Z is the version number, i.e., “capsid-webapp-1.0.2.war”.

**CaPSID** is designed as three separate components: A database, a pipeline and a web application. These components can be installed together or on separate computers.

## Dependencies
The following instructions assume you have installed the required dependencies. See the [[Dependencies|Dependencies]] page for installation instructions. Note that CaPSID requires Python 2.7 and Java 7. 

## Database

See the [[Dependencies|Dependencies]] page for installation instructions. 

## Pipeline
**CaPSID**'s pipline is available as a package in the [Python Package Index](http://pypi.python.org/pypi/capsid).

### Installing with pip
[pip][] is the preferred installation method:

    $ sudo pip install capsid  

To get a specific version:

    $ sudo pip install capsid==1.0

To upgrade using pip:

    $ sudo pip install -U capsid

[pip]: http://www.pip-installer.org/en/latest/index.html

### Installing with easy_install
If you must install **CaPSID** using [setuptools](http://pypi.python.org/pypi/setuptools) do:
    
    $ sudo easy_install capsid

To upgrade do:

    $ sudo easy_install -U capsid

### Building from sources
If you'd rather install directly from the source, check out the latest source from github:

    $ git clone git://github.com/capsid/capsid-pipeline.git capsid
    $ cd capsid
    $ sudo python setup.py install

## Web Application

**CaPSID** Web Application distributions are located at https://github.com/capsid/capsid-webapp/releases and released as both a Debian package and as a war - *web application archive* - file, e.g., capsid-webapp-1.0.war:

    capsid-X.Y.Z_all.deb       Debian installable package, including an embedded web server
    capsid-webapp-X.Y.Z.war    WAR file containing the web application where X.Y.Z is the version number

**CapSID** can be run using either its embedded Jetty server or using a dedicated web server.  

## Running the Web Application

First of all, you’ll need Apache Maven (http://maven.apache.org/download.cgi), which will itself need Java (a JDK version). Go for the most recent Maven, as we’ve had issues with older ones. If you’re using Debian or Ubuntu VMs, the OpenJDK is fine. On a Mac, you’ll need the Oracle Java JDK. You will need Java 7 version.

When you have installed Maven, you should be able to run CaPSID using:

     $ git clone https://github.com/capsid/capsid-webapp.git 
     $ cd capsid-webapp/capsid-webapp-app/
     $ mvn grails:run-app

The server should now be available at `http://localhost:8080/capsid-webapp-app`



### Using the Debian installer package

The easiest way to get the web application up and running is to use the Debian package. Before installing it, you will typically want to install its dependencies, using the following commands:

    $ sudo apt-get install -y openjdk-7-jre adduser daemon psmisc

If you're running the MongoDB database on the same system, you will likely already have installed it to support the pipeline. Otherwise, when you install CaPSID, it will prompt you for the settings needed to connect to the MongoDB database. If you are running everything on a single system, the default settings will usually be appropriate. 

    $ sudo dpkg -i capsid-X.Y.Z_all.deb

By default, the installer sets up CaPSID as a service running on port 3000. For a secure deployment, we strongly recommend using a reverse proxy such as [nginx](http://nginx.org/en/) to accept encrypted SSL connections and then connect to the embedded Jetty. This also delivers higher performance than using CaPSID alone. 

### Using a Configuration File *(Optional)*

A Configuration file can usually be skipped for development, but is recommended during production. You will need a configuration file if your setup needs *any* of the following features:

- The database and the web application to be run on *different* computers
- LDAP used for login authorization
- Creation of new user accounts

See [[Creating a Configuration File|Creating a Configuration File]] for instructions on how to properly put together the configuration file for the web application.

After creating the Configuration file, you can load the settings into **CaPSID**. This can be done by one of 3 ways:

- same directory
- defining an `ENVIRONMENT VARIABLE`
- defining a `Java System Property` at startup

#### Same Directory

The simplest way of making **CaPSID** load your `capsid-config.groovy` file is by putting it in the same directory as the war file:

    $ mv capsid-config.groovy /PATH_TO_CAPSID_WAR/ 

Note that this only works when deploying as a standalone application (not within Tomcat or Jetty).

#### Environment Variable

If you would like the keep the configuration file separate from the war file, you can do so by setting an `ENVIRONMENT VARIABLE`. Create a variable called `CAPSID_CONFIG_PATH` and have it point to you configuration file:

    $ export CAPSID_CONFIG_PATH=/PATH_TO_CONFIG/capsid-config.groovy

You can add this to your ``/etc/environment`` so they are set automatically when the server restarts:

    $ sudo echo CAPSID_CONFIG_PATH=/PATH_TO_CONFIG/capsid-config.groovy >> /etc/environment
    $ source /etc/environment

#### Java System Property

You can specify where to find the config file as a Java startup option:

    $ java -DCAPSID_CONFIG_PATH=/PATH_TO_CONFIG/capsid-config.groovy -jar capsid.war

For Tomcat, this value can be specified through `JAVA_OPTS` (by editing the ``/etc/default/tomcat6`` file)

### Using the Embedded Jetty Server

Start the embedded Jetty server using the following command:

    $ java -jar capsid-webapp-X.Y.Z.war

The server should now be available at `http://localhost:8080/capsid/`

### Using a Dedicated Java Web Server

To run the **CaPSID** web application using a web server (ie. [Jetty][], [Tomcat][]) you should [download](https://github.com/capsid/capsid-webapp/downloads) the latest war file and move it somewhere your web server can find it:

    $ mv capsid-webpapp-X.Y.Z.war /PATH_TO_WEBSERVER/capsid.war

[Jetty]: http://www.eclipse.org/jetty/
[Tomcat]: http://tomcat.apache.org/

You may need to restart your Java web server at this point. If it is running on your local computer you should be able to see **CaPSID** at `http://localhost:8080/capsid` otherwise it will be located at `your.webserver.address:8080/capsid`

### Building from sources
To build the web application from source, you will need [Maven](http://maven.apache.org/) installed, then you can issue the following commands:

    $ git clone git://github.com/capsid/capsid-webapp.git capsid-webapp
    $ cd capsid-webapp
    $ mvn -P ci-build

Continue to the [[Tutorial|Tutorial]] for step-by-step instructions on how the use **CaPSID**.