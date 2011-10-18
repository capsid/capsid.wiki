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

Adding `JAVA_HOME` to `/etc/environment`:

    JAVA_HOME=/usr/lib/jvm/java-6-sun
    
You may need to source the file before it will work:
    
    source /etc/environment