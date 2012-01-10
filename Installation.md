To install and run CaPSID you will need to download the pipeline and the web application. See the [[Release Notes|Release Notes]] for links to the latest version.

The web application archives are called capsid-webapp-X.Y.Z.war where X.Y.Z is the version, e.g. “1.0.2”.

CaPSID is designed as three separate components: A database, a pipeline and a web application. These components can be installed together or on separate computers.

## Dependencies
The following instruction assume you have installed the required dependencies. See the [[Dependencies|Dependencies]] page for a installation instructions. 

## Database
To start running CaPSID you will need a working installation of MongoDB (1.8.3+) that will be used by both the pipeline and web application. Start the MongoDB service by running:

    $ mongod

## Pipeline
CaPSID's pipline is available as a package in the [Python Package Index](http://pypi.python.org/pypi/capsid).

### Installing with Pip
[Pip][] is the preferred installation method on platforms other than Windows:

    $ sudo pip install capsid  

To get a specific version of CaPSID:

    $ sudo pip install capsid==1.0

To upgrade using pip:

    $ sudo pip install --upgrade capsid

[Pip]: http://www.pip-installer.org/en/latest/index.html

### Installing with easy_install
If you must install CaPSID using [setuptools](http://pypi.python.org/pypi/setuptools) do:
    
    $ sudo easy_install capsid

To upgrade do:

    $ sudo easy_install -U capsid

### Building from sources
If you'd rather install directly from the source, check out the latest source from github:

    $ git clone git://github.com/capsid/capsid-pipeline.git capsid
    $ cd capsid
    $ sudo python setup.py install --user   # installs to your home directory -- requires Python >= 2.6
    or
    $ python setup.py build
    $ sudo python setup.py install --prefix=/usr/local   # installs to /usr/local

## Web Application

CaPSID Web Application distributions are located at https://github.com/capsid/capsid-webapp/downloads and released as war - *web application archive* - files, with the .war extension, e.g., capsid-webapp-1.0.war:

    capsid-webapp-X.Y.Z.war    WAR file containing the web application

To run the CaPSID web application you should download the war file and move it somewhere your Java web server can find it:

    $ mv capsid-webpapp-X.Y.Z.war /PATH_TO_WEBSERVER/capsid.war

### Configuration File (Optional)

Next you should move the capsid configuration files. For now lets put them in the same folder as the war file:

    $ mv capsid-config.groovy /PATH_TO_WEBSERVER/ 

Now you will need to create two ``ENVIRONMENT VARIABLES`` called ``CAPSID_CONFIG_LOCATION`` and ``CAPSID_DATASOURCE_LOCATION`` that will point to the location of ``capsid-config.groovy`` and  ``capsid-config.groovy`` respectively:

    CAPSID_CONFIG_LOCATION=/PATH_TO_WEBSERVER/capsid-config.groovy
    CAPSID_DATASOURCE_LOCATION=/PATH_TO_WEBSERVER/capsid-datasource.groovy

You can add those lines to your ``/etc/environment`` so they are automatically set when the server restarts.

#### LDAP
You can connect to CaPSID using you LDAP server by uncommenting the following lines ``capsid-config.groovy`` and using your LDAP settings:

    grails.plugins.springsecurity.ldap.context.anonymousReadOnly = true
    grails.plugins.springsecurity.ldap.context.server = 'ldap://'
    grails.plugins.springsecurity.ldap.search.base = 'dc=,dc=,dc='
    grails.plugins.springsecurity.ldap.authorities.groupSearchBase = 'ou=Groups,dc=,dc=,dc='
    grails.plugins.springsecurity.ldap.authorities.groupSearchFilter = 'memberUid={1}'
    grails.plugins.springsecurity.ldap.authorities.retrieveDatabaseRoles = true

See the [spring-security-ldap][] documentation for more details.

[spring-security-ldap]: http://burtbeckwith.github.com/grails-spring-security-ldap/docs/manual/index.html

#### DataSource
Point the CaPSID webapp to your MongoDB server by editing the following lines in ``capsid-datasource.groovy``:

    grails.mongo.host = "localhost"
    grails.mongo.databaseName = "capsid"
    // Comment username and password if your database doesn't have a login
    grails.mongo.username = ""
    grails.mongo.password = ""

### Restart Web Server
You may need to restart your Java Web Server at this point. If it is running on your local computer you should be able to see CaPSID running at http://localhost:8080/capsid

**Make sure you are using Sun/Oracle's Java and not OpenJDK and that your Web Server is pointing to the right JDK**