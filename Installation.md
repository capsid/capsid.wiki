To install and run CaPSID you will need to download the pipeline and the web application. See the [[Release Notes|Release Notes]] for links to the latest version.

The web application archives are called capsid-webapp-X.Y.Z.war where X.Y.Z is the version, e.g. “1.0.2”.

CaPSID is designed as three separate components: A database, a pipeline and a web application. These components can be installed together or on separate computers.

## Dependencies
- [MongoDb][] - Scalable, high-performance, open source, document-oriented database. 
- [Sun Java 6][Java] - Needed for Grails Applications - Version >= **1.6.0_26**
- [Python][] - Python 2.6+ supported. No support for Python 3 at the moment.
- Java Web Server needed to run the CaPSID web application
- [SamTools][]
- [Picard][]

[MongoDB]: http://www.mongodb.org/ 
[Java]: http://www.java.com/en/
[Python]: http://www.python.org/
[SamTools]: http://samtools.sourceforge.net/
[Picard]: http://picard.sourceforge.net/index.shtml

## Database
To start running CaPSID you will need a working installation of MongoDB (1.8.3+) that will be used by both the pipeline and web application. Start the MongoDB service by running:

    $ mongod

For full instructions on how to install MongoDB on Ubuntu see their [Installation Guide](http://www.mongodb.org/display/DOCS/Ubuntu+and+Debian+packages).

## Pipeline
CaPSID's pipline is available as a package in the [Python Package Index](http://pypi.python.org/pypi/capsid).

### Dependencies
In order to run CaPSID's pipeline, you will need to install the following dependencies:

- [BioPython][] - Tools for biological computation.
- [PyMongo][] - Python module needed for working with MongoDB.
- [pysam][] -  Python module for reading and manipulating Samfiles.
- [bx-python][] - Python library and associated set of scripts to allow for rapid implementation of genome scale analyses.

[BioPython]: http://biopython.org/wiki/Main_Page
[PyMongo]: http://api.mongodb.org/python/current/
[pysam]: http://code.google.com/p/pysam/
[bx-python]: https://bitbucket.org/james_taylor/bx-python/wiki/Home

For more detailed instructions on how to install the dependencies, pick your operating system from this list:

- [[Installing CaPSID dependencies on Ubuntu|Installing on Ubuntu]]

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
If you'd rather install directly from the source (i.e. to stay on the bleeding edge), check out the latest source from github:

    $ git clone git://github.com/capsid/capsid-pipeline.git capsid
    $ cd capsid
    $ sudo python setup.py install --user   # installs to your home directory -- requires Python >= 2.6
    or
    $ python setup.py build
    $ sudo python setup.py install --prefix=/usr/local   # installs to /usr/local

## Web Application

CaPSID Web Application distributions are located at https://github.com/capsid/capsid-webapp/downloads :

    capsid-webapp-X.Y.Z.war    WAR file containing the web application
    capsid-config.groovy       Configuration file written in Groovy
    capsid-datasource.groovy   Data Sources file written in Groovy

### Dependencies
To run the Grails web application you will have to install Sun/Oracle JDK and JRE:

- [[Installing Oracle Java on Ubuntu|Installing Oracle Java on Ubuntu]]

Web app releases are in war - *web application archive* - files, with the .war extension, e.g., capsid-webapp-1.0.war. To install the CaPSID web application you should extract the tar.gz to a temp folder and put the war file somewhere Tomcat can find it:

    $ tar -xvf capsid-webapp-X.Y.Z.tar.gz
    $ mv capsid-webpapp-X.Y.Z.war /PATH_TO_WEBSERVER/capsid.war

Next you should move the capsid configuration files. For now lets put them in the same folder as the war file:

    $ mv capsid-config.groovy /PATH_TO_WEBSERVER/
    $ mv capsid-datasource.groovy /PATH_TO_WEBSERVER/ 

Now you will need to create two ``ENVIRONMENT VARIABLES`` called ``CAPSID_CONFIG_LOCATION`` and ``CAPSID_DATASOURCE_LOCATION`` that will point to the location of ``capsid-config.groovy`` and  ``capsid-config.groovy`` respectively:

    CAPSID_CONFIG_LOCATION=/PATH_TO_WEBSERVER/capsid-config.groovy
    CAPSID_DATASOURCE_LOCATION=/PATH_TO_WEBSERVER/capsid-datasource.groovy

You can add those lines to your ``/etc/environment`` so they are automatically set when the server restarts.

### Configuration
[[Templates for Configuration files|Templates for Configuration files]] 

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