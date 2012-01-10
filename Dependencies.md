## Supported OS

CaPSID supports Linux and OS X platforms. Currently tested on:

- Ubuntu 10.04+
- Mac OS X 10.6+ 

## Database

[MongoDB][] - Scalable, high-performance, open source, document-oriented database. 

[Ubuntu and Debian packages installation guide](http://www.mongodb.org/display/DOCS/Ubuntu+and+Debian+packages).  
[CentOS and Fedora packages installation guide](http://www.mongodb.org/display/DOCS/Ubuntu+and+Debian+packages).  
Mac OS X using [Homebrew][]:

    brew mongodb

[MongoDB]: http://www.mongodb.org/downloads
[Homebrew]: http://mxcl.github.com/homebrew/

## Web Application
- [Sun Java 6][Java] - Needed for Grails Applications - Version >= **1.6.0_26**
- Java Web Server *(Optional)*

[Java]: http://www.java.com/en/

To run the web application you will have to install Oracle JDK:

- [[Installing Oracle Java on Ubuntu|Installing Oracle Java on Ubuntu]]

## Pipeline

In order to run CaPSID's pipeline, you will need to install the following dependencies:

- [Python][] - Python 2.6+ supported. No support for Python 3 at the moment.
- [SamTools][] *(Optional)*
- [Picard][] *(Optional)*

[Python]: http://www.python.org/
[SamTools]: http://samtools.sourceforge.net/
[Picard]: http://picard.sourceforge.net/index.shtml

Installing Python on Ubuntu:

    sudo apt-get install python python-dev

Python modules 

- [BioPython][] - Tools for biological computation.
- [PyMongo][] - Python module needed for working with MongoDB.
- [pysam][] -  Python module for reading and manipulating Samfiles.
- [bx-python][] - Python library and associated set of scripts to allow for rapid implementation of genome scale analyses.

[BioPython]: http://biopython.org/wiki/Main_Page
[PyMongo]: http://api.mongodb.org/python/current/
[pysam]: http://code.google.com/p/pysam/
[bx-python]: https://bitbucket.org/james_taylor/bx-python/wiki/Home

For more detailed instructions on how to install the dependencies, pick your operating system from this list:

- [[Installing CaPSID dependencies on Ubuntu|Installing CaPSID dependencies on Ubuntu]]
