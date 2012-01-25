## For installing dependencies see the bottom of this page.

## Supported OS

**CaPSID** supports Linux and OS X platforms. Currently tested on:

- [Ubuntu][] 10.04+ | [Mac OS X][] 10.6+

[Ubuntu]: http://www.ubuntu.com/ 
[Mac OS X]: http://www.apple.com/macosx/

## Database

[MongoDB][] - Scalable, high-performance, open source, document-oriented database. 
[MongoDB]: http://www.mongodb.org/downloads

For more information on MongoDB's security, see [Security and Authentication](http://www.mongodb.org/display/DOCS/Security+and+Authentication)

## Web Application
- [Java 6][Java] - Needed for Grails Applications - Version >= **1.6.0_20**
- Java Web Server - [Jetty][] | [Tomcat][] *(Optional)*

[Java]: OpenJDK http://openjdk.java.net/projects/jdk6/ or Oracle Java http://java.oracle.com
[Jetty]: http://www.eclipse.org/jetty/
[Tomcat]: http://tomcat.apache.org/

## Pipeline

In order to run **CaPSID**'s pipeline, you will need the following dependencies:

- [Python][] - Python 2.6+ supported. No support for Python 3 at the moment.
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

# Installing Dependencies
For more detailed instructions on how to install the dependencies, pick your operating system from this list:

- [[Installing CaPSID dependencies on Ubuntu|Installing CaPSID dependencies on Ubuntu]]
- [[Installing CaPSID dependencies on Mac OS X|Installing CaPSID dependencies on Mac OS X]]