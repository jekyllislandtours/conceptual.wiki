
* Ensure maven is installed else install via 

On Linux:
```shell 
sudo apt-get install maven
```

Or for a Mac
```
brew install maven
```

* Download Tupl Jar from https://github.com/cojen/Tupl/releases/download/v1.4.4/tupl-1.4.4.jar
* Install Tupl locally.
```shell
mvn install:install-file -Dfile=tupl-1.4.4.jar -DgroupId=org.cojen -DartifactId=tupl -Dversion=1.4.4 -Dpackaging=jar
```

Checkout conceptual and install to local maven repo
```shell
lein install
```