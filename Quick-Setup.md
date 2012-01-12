only localhost
assumptions:

- all on localhost
- not ldap

for development only, not production

## Dependencies

The following instructions assume you have installed the required dependencies. See the [[Dependencies|Dependencies]] page for a installation instructions.  
**NOTE:** You will **NOT** need to install any of the *Optional* modules for this Quick Start.

## Pipeline

### Installing with pip
[pip][] is the preferred installation method:

    $ sudo pip install capsid

[pip]: http://www.pip-installer.org/en/latest/index.html

## Web Application

[Download](https://github.com/capsid/capsid-webapp/downloads) the latest **CaPSID** Web Application to your computer:

    capsid-webapp-X.Y.Z.war    WAR file containing the web application where X.Y.Z is the version number

### Starting the Embedded Jetty Server

Start the **CaPSID** web application using the following command:

    $ java -jar capsid-webapp-X.Y.Z.war

The server should now be available at `http://localhost:8080/capsid/`

See [[Installation|Installation]] for a more detailed installation guide or continue to the [[Tutorial|Tutorial]] for step-by-step instructions on how the use **CaPSID**.