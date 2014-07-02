# Developer Documentation (Maven)

* Version and Command Line
* Building
* Dependencies
* cxf-codegen-plugin

## Version and Command Line
The recommended development environment for this project is Eclipse. Once you have the source code cloned to your local machine, you will most likely import it into Eclipse as a maven project. Eclipse can perform all the maven tasks from within its environment. If you only need to build the source into a packaged war file then all you need is Maven installed. Technically you don't _need_ Maven to build the project, but using Maven combines all the Java compilation and packaging steps into one command. Once Maven is installed you should be able to call the Maven application from anywhere in a command shell:

`mvn -version`


## Building
We are using Maven version 3 for this project. Any version starting with 3 should be fine.
Maven is a command line tool that makes use of a file named, "pom.xml". To invoke Maven to do anything you must be in the directory where the pom.xml file is. For this project it would be the directory that you cloned the source code from your remote fork. From that directory (in a command shell) you will call the Maven application (mvn) and pass a list of tasks as arguments. To build this project run this command:

`mvn package`

Any time you want to build the project again make sure you remove all the previously built files. You can tell Maven to do this with this command:

`mvn clean`

You can also combine Maven tasks in a series of arguments:

`mvn clean package`

When Maven builds the project there will be a lot of information output to the console. If there were no problems that prevented Maven from building the source into a war package file then you will see a

    -----------------------------------------------
    BUILD SUCCESS
    -----------------------------------------------

The built war file will be located in the `target` directory. It will be named `EdExchange.war`


## Dependencies
### javax.servlet, javax.servlet.jsp, jstl, taglibs
These are included because the end result is a war file that is to be launched from Tomcat. The servlet and servlet.jsp have the `provided` scope because Tomcat already has those jars available.

### org.apache.cxf (cxf-rt-frontend-jaxws, cxf-rt-transports-http, cxf-xjc-runtime)
These are for the Apache CXF to use in converting the wsdl, binding, and xsd files into Java code. They're also for the interaction of the generated sources.

### spring-web
The web front-end of the generated cxf web service uses some spring framework classes. I have no doubt we will be including more spring dependencies in the future.

### commons-logging and junit
These are required by other dependencies.

## cxf-codegen-plugin
This plugin generates Java source code from the wsdl, binding, and xsd files. It does this prior to compiling the project's main Java files so that any references will not generate an error. There is too much information on how this works to explain here, so please refer to the Apache CXF documentation:

[http://cxf.apache.org/docs/index.html](http://cxf.apache.org/docs/index.html)

The Maven plugin documentation is here:

[http://cxf.apache.org/docs/maven-cxf-codegen-plugin-wsdl-to-java.html](http://cxf.apache.org/docs/maven-cxf-codegen-plugin-wsdl-to-java.html)

