- [Supported OS](#os)
- [Database](#database)
- [Wep Application](#webapp)
- [Pipeline](#pipeline)
- [Installing Dependencies](#dependencies)

## <a name="os">Supported OS</a>

**CaPSID** supports Linux and OS X platforms. Recommended platform:

- [Ubuntu][] 11.10, 12.04

Also tested on:

- [Ubuntu][] 10.04+ | [Mac OS X][] 10.6+

[Ubuntu]: http://www.ubuntu.com/ 
[Mac OS X]: http://www.apple.com/macosx/

## <a name="database">Database</a>

[MongoDB][] - Scalable, high-performance, open source, document-oriented database. 
[MongoDB]: http://www.mongodb.org/downloads

For more information on MongoDB's security, see [Security and Authentication](http://www.mongodb.org/display/DOCS/Security+and+Authentication)

## <a name="webapp">Web Application</a>
- Java 6 - Needed for Grails Applications - [OpenJDK][] | [Oracle Java][]
- Java Web Server - [Jetty][] | [Tomcat][] *(Optional)*

[OpenJDK]: http://openjdk.java.net/projects/jdk6/
[Oracle Java]: http://java.oracle.com
[Jetty]: http://www.eclipse.org/jetty/
[Tomcat]: http://tomcat.apache.org/

## <a name="pipeline">Pipeline</a>

In order to run **CaPSID**'s pipeline, you will need the following dependencies:

- [Python][] - Python 2.7 required. No support for Python 3 at the moment.
- Python Modules - [pip][] | [Cython][] | [numpy][] | [BioPython][] | [PyMongo][] | [pysam][] | [bx-python][] | [anyjson][] | [mongokit][]
- [Picard][] *(Optional)*

[Python]: http://www.python.org/
[pip]: http://www.pip-installer.org/en/latest/index.html
[Cython]: http://cython.org/
[numpy]: http://numpy.scipy.org/
[BioPython]: http://biopython.org/wiki/Main_Page
[PyMongo]: http://api.mongodb.org/python/current/
[pysam]: http://code.google.com/p/pysam/
[bx-python]: https://bitbucket.org/james_taylor/bx-python/wiki/Home
[anyjson]: http://pypi.python.org/pypi/anyjson/
[mongokit]: http://namlook.github.com/mongokit/
[Picard]: http://picard.sourceforge.net/index.shtml

## <a name="dependencies">Installing Dependencies<a>
For more detailed instructions on how to install the dependencies, pick your operating system from this list:

- [[Installing CaPSID dependencies on Ubuntu 11.10|Installing CaPSID dependencies on Ubuntu 11.10]]
- [[Installing CaPSID dependencies on Ubuntu 11.10|Installing CaPSID dependencies on Ubuntu 12.04]]
- [[Installing CaPSID dependencies on other Linux/UNIX systems|Installing CaPSID dependencies on other Linux/UNIX systems]]