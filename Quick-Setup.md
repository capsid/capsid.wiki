This Quick Setup is designed to get **CaPSID** up and running as quickly and easily as possible. For production it is recommended to use the full [[Installation|Installation]] guide, but for development or testing this method should be sufficient. 

In order to reduce dependencies and simplify installation a couple assumptions must be made:

- The Database, Pipeline and Web Application will all be run on the `localhost` computer
- LDAP is not being used
- No new users will be created (An admin level user will be automatically created on first run)

## Dependencies

For detailed instructions on how to install the dependencies, pick your operating system from this list:

- [[Installing CaPSID dependencies on Ubuntu 11.10|Installing CaPSID dependencies on Ubuntu 11.10]]
- [[Installing CaPSID dependencies on other Linux/UNIX systems|Installing CaPSID dependencies on other Linux/UNIX systems]]

## Pipeline

### Installing with pip
[pip][] is the preferred installation method:

    $ git clone https://github.com/capsid/capsid-pipeline.git
    $ cd capsid-pipeline
    $ sudo pip install -e . 

[pip]: http://www.pip-installer.org/en/latest/index.html

## Web Application

[Download](https://github.com/capsid/capsid-webapp/downloads) the latest **CaPSID** Web Application to your computer:

    capsid-X.Y.Z.war    WAR file containing the web application where X.Y.Z is the version number

### Starting the Embedded Jetty Server

Before starting **CaPSID** web application first make sure that Tomcat is not running:

    $ sudo /etc/init.d/tomcat6 stop

Start the **CaPSID** web application using the following command:

    $ java -jar capsid-X.Y.Z.war

The server should now be available at `http://localhost:8080/capsid/`

See [[Installation|Installation]] for a more detailed installation guide or continue to the [[Tutorial|Tutorial]] for step-by-step instructions on how the use **CaPSID**.