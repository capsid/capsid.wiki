This Quick Setup is designed to get **CaPSID** up and running as quickly and easily as possible. For production it is recommended to use the full [[Installation|Installation]] guide, but for development or testing this method should be sufficient. 

In order to reduce dependencies and simplify installation a couple assumptions must be made:

- The Database, Pipeline and Web Application will all be run on the `localhost` computer
- LDAP is not being used
- No new users will be created (An admin level user will be automatically created on first run)

## Dependencies

For detailed instructions on how to install the dependencies, pick your operating system from this list:

- [[Installing CaPSID dependencies on Ubuntu 11.10|Installing CaPSID dependencies on Ubuntu 11.10]]
- [[Installing CaPSID dependencies on Ubuntu 12.04|Installing CaPSID dependencies on Ubuntu 12.04]]
- [[Installing CaPSID dependencies on other Linux/UNIX systems|Installing CaPSID dependencies on other Linux/UNIX systems]]
- 
## Pipeline

### Installing with pip
[pip][] is the preferred installation method:

    $ git clone https://github.com/capsid/capsid-pipeline.git
    $ cd capsid-pipeline
    $ sudo pip install -e . 

[pip]: http://www.pip-installer.org/en/latest/index.html

## Web Application

First of all, you’ll need Apache Maven (http://maven.apache.org/download.cgi), which will itself need Java (a JDK version). Go for the most recent Maven, as we’ve had issues with older ones. If you’re using Debian or Ubuntu VMs, the OpenJDK is fine. On a Mac, you’ll need the Oracle Java JDK. You will need Java 7 version.

When you have installed Maven, you should be able to run CaPSID using:

     $ git clone https://github.com/capsid/capsid-webapp.git 
     $ cd capsid-webapp/capsid-webapp-app/
     $ mvn grails:run-app

The server should now be available at `http://localhost:8080/capsid-webapp-app`

See [[Installation|Installation]] for a more detailed installation guide or continue to the [[Tutorial|Tutorial]] for step-by-step instructions on how the use **CaPSID**.