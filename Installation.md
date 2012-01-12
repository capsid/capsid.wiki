To install and run **CaPSID** you will need to download the pipeline and the web application. See the [[Release Notes|Release Notes]] for a list of changes in the latest version.

The web application archives are release in the format capsid-webapp-X.Y.Z.war, where X.Y.Z is the version number, i.e., “capsid-webapp-1.0.2.war”.

**CaPSID** is designed as three separate components: A database, a pipeline and a web application. These components can be installed together or on separate computers.

## Dependencies
The following instructions assume you have installed the required dependencies. See the [[Dependencies|Dependencies]] page for installation instructions. 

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

**CaPSID** Web Application distributions are located at https://github.com/capsid/capsid-webapp/downloads and released as war - *web application archive* - files, with the .war extension, e.g., capsid-webapp-1.0.war:

    capsid-webapp-X.Y.Z.war    WAR file containing the web application where X.Y.Z is the version number

**CapSID** can be run using either its embedded Jetty server or using a dedicated web server.  

### Using a Configuration File *(Optional)*

A Configuration file can usually be skipped for development, but is recommended during production. You will need a configuration file if your setup needs *any* of the following features:

- The database and the web application to be run on *different* computers
- LDAP used for login authorization
- Creation of new user accounts

See [[Creating a Configuration File|Creating a Configuration File]] for instructions on how to properly put together the configuration file for the web application.

After creating the Configuration file,  you should move them into the same folder as the war file:

    $ mv capsid-config.groovy /DIR_CONTAINING_CAPSID/ 

Now you will need to create two ``ENVIRONMENT VARIABLES`` called ``CAPSID_CONFIG_LOCATION`` and ``CAPSID_DATASOURCE_LOCATION`` that will point to the location of ``capsid-config.groovy`` and  ``capsid-config.groovy`` respectively:

    CAPSID_CONFIG_LOCATION=/PATH_TO_WEBSERVER/capsid-config.groovy

You can add those lines to your ``/etc/environment`` so they are automatically set when the server restarts.

### Using the Embedded Jetty Server

Start the embedded Jetty server using the following command:

    $ java -jar capsid-webapp-X.Y.Z.war

The server should now be available at http://localhost:8080/capsid/

### Using a dedicated Java Web Server

To run the **CaPSID** web application using a web server (ie. [Jetty][], [Tomcat][]) you should [download](https://github.com/capsid/capsid-webapp/downloads) the latest war file and move it somewhere your web server can find it:

    $ mv capsid-webpapp-X.Y.Z.war /PATH_TO_WEBSERVER/capsid.war

[Jetty]: http://www.eclipse.org/jetty/
[Tomcat]: http://tomcat.apache.org/

**Make sure you are using Sun/Oracle's Java and not OpenJDK and that your Web Server is pointing to the right JDK**

You may need to restart your Java Web Server at this point. If it is running on your local computer you should be able to see **CaPSID** at `http://localhost:8080/capsid` otherwise it will be located at `your.webserver.address:8080/capsid`

Continue to the [[Tutorial|Tutorial]] for step-by-step instructions on how the use CaPSID.