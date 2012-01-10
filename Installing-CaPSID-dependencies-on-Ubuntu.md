## Database
MongoDB can be either be [downloaded](http://www.mongodb.org/downloads) or installed using the [Ubuntu package manager](http://www.mongodb.org/display/DOCS/Ubuntu+and+Debian+packages).  

## Web Application
### Installing Oracle Java on Ubuntu

Installing Oracle Java on Ubuntu 10.04/10.10 using apt-get:

    sudo add-apt-repository "deb http://archive.canonical.com/ lucid partner"
    sudo apt-get update
    sudo apt-get install sun-java6-jre sun-java6-bin sun-java6-jdk sun-java6-plugin sun-java6-fonts
    sudo update-java-alternatives -s java-6-sun

Installing Oracle Java on Ubuntu 11.04+ using apt-get:

    sudo add-apt-repository "deb http://archive.canonical.com/ natty partner"
    sudo apt-get update
    sudo apt-get install sun-java6-jre sun-java6-bin sun-java6-jdk sun-java6-plugin sun-java6-fonts
    sudo update-java-alternatives -s java-6-sun

Make sure you version of Java is at least *1.6.0_26*:

    $ java -version
    java version "1.6.0_26"
    Java(TM) SE Runtime Environment (build 1.6.0_26-b03)
    Java HotSpot(TM) 64-Bit Server VM (build 20.1-b02, mixed mode)

Adding `JAVA_HOME` to `/etc/environment`:

    JAVA_HOME=/usr/lib/jvm/java-6-sun
    
You may need to source the file before it will work:
    
    source /etc/environment

### Installing a Java Web Server (Optional)

If you do not wish to run CaPSID using its embedded web server, you will need to install your own. One of the following is recommend:  

 - [Jetty][] - `sudo apt-get install jetty`
 - [Tomcat][] - `sudo apt-get install tomcat7`

[Jetty]: http://www.eclipse.org/jetty/
[Tomcat]: http://tomcat.apache.org/

## Pipeline