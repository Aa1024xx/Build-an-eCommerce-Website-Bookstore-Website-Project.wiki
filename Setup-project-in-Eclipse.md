## Setup Project in Eclipse ##

### Create Java Dynamic Web Project ###
 + Create  Dynamic  Web & Maven Project<br/>
 + Configure Dependencies<br/>
 + Create Java Packages<br/>
 + Create Directory Structure in WebContent<br/>
 + Add Tomcat Server<br/>
 + Create Home Page & Test<br/>

#### Create Project ####
>Create dynamic web project<br/>
>Project name: Bookstore Website<br/>
>Check Java version + project facets<br/>
>Convert to maven project<br/>

#### Maven Quick Guide ####
> Maven is a build automation tool<br/>
> Project object model: pom.xml<br/>
> Dependency:<br/>
    - groupId: the domain name of the JAR provider<br/>
    - artifactId: the name of the JAR file without version<br/>
    - version: the version of the JAR file<br/>
    - scope: compile, provided, runtime, test, system<br/>
 scope determines how the JAR file is used in the project.<br/>
 + compile is the default scope: the dependency is required at compilation and runtime<br/>
 + provided: the dependency is required at compile time, but expect the JDK or a container like Tomcat server to provide the dependency at runtime<br/>
 + runtime: the dependency is not required for compilation, but it is required for execution<br/>
 + test: the dependency is not required for normal use of the application, and is only available for the test compilation and execution phases<br/>
 + system: similar to provided scope, but the JAR file has to be provided explicitly<br/>
> [Maven central repository](https://search.maven.org)<br/>

#### Configure Dependencies in Maven ####
 + Hibernate Core:
     - [hibernate-core](https://search.maven.org/artifact/org.hibernate/hibernate-core/5.4.12.Final/jar)
     - scope:compile
 + MySQL Connector Java:
     - [mysql-connector-java](https://search.maven.org/artifact/mysql/mysql-connector-java/8.0.19/jar)
     - scope:runtime
 + Java Servlet API:
     - [javax.servlet-api](https://search.maven.org/artifact/javax.servlet/javax.servlet-api/3.0.1/jar)
     - scope:provided
 + JSP API:
     - [javax.servlet.jsp-api](https://search.maven.org/artifact/javax.servlet/jsp-api/2.0/jar)
     - scope:provided
 + JSTL:
     - [jstl](https://search.maven.org/artifact/jstl/jstl/1.2/jar)
     - scope:compile
 + Check Java Version 1.8

#### Create Java Packages ####
 + Top level package:
     - com.bookstore
 + Sub packages:
     - com.bookstore.entity --> classes / model classes
     - com.bookstore.dao
     - com.bookstore.service
     - com.bookstore.controller
 + Admin's controller base package:
     - com.bookstore.controller.admin
 + Frontend's controller base package:
     - com.boolstore.controller.frontend

#### Create Directory Structure in WebContent ####
 + WebContent:
     - admin --> backend
     - frontend 
     - error --> JSP files that display error message
     - images 
     - js 
     - CSS --> Cascading Style Sheet files
 + INF:
     - web.xml --> application configuration

#### Add Tomcat Server in Eclipse ####
 + Add Tomcat Server
 + Start & Stop Server

#### Create Home Page ####
 + Create index.jsp
 + Start server
 + Test index.jsp
 + Stop server