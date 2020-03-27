## Create Java Model Classes ##

> Introduction to JPA & Hibernate<br/>
> Create a model class manually<br/>
> Generate model classes using Hibernate reverse engineering tool<br/>
> Model classes: Users, Category, Book, Customer, Review, BookOrder & OrderDetail

### Introduction to JPA & Hibernate ###
> Introduction to JPA<br/>
> Introduction to Hibernate

#### Java Persistence API (JPA) ####
 + JPA is a Java API specification for relational data management in applications using Java SE and Java EE
 + Version used: JPA 2.1
 + API Package: javax.persistence
 + Java Persistence Query Language(JPQL)
 + Implementations: Hibernate, EclipseLink, OpenJPA...

#### Hibernate Framework #### 
 + Hibernate is an Object-Relational Mapping Framework
 + Hibernate is an implementation (or provider) of JPA
 + Hibernate ORM: Core
     - Domain model persistence for relational databases
 + Hibernate Search:
     - full-text search for domain model
 + Hibernate Validator:
     - constraints for domain model
 + Hibernate OGM:
     - domain model persistence for NoSQL databases
 + Hibernate Tools:
     _ Plugins for Eclipse: Mapping Editor, Console, Reverse Engineering...


### Mapping a Model Class Manually ###
> Entity Relationship Diagram<br/>
> Model Class Diagram<br/>
> Create a POJO class<br/>
> Using JPA annotations<br/>
> Create JPA config file<br/>
> Code a test program

#### Entity Relationship Diagram ####
The diagram:<br/>
![Entity Relationship Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/Entity%20Relationship%20Diagram.png)<br/>

#### Model Class Diagram ####
The diagram:<br/>
![Model Class Diagram](https://github.com/Aa1024xx/Build-an-eCommerce-Website-Bookstore-Website-Project/blob/master/images/Model%20Class%20Diagram.png)<br/>

#### JPA's Annotations ####
 + @Entity
 + @Table
 + @Column
     - [reference](https://blog.csdn.net/qq_16769857/article/details/80347459)
 + @Id
     - [reference](https://www.cnblogs.com/xuwenjin/p/8830850.html)
 + @GeneratedValue
     - [reference](https://blog.csdn.net/sswqzx/article/details/84337921)

[Hibernate Home Page](http://hibernate.org)<br/>
[Java Persistence API Javadoc](https://docs.oracle.com/javaee/7/api/javax/persistence/package-summary.html)<br/>
[Java Hibernate JPA Annotations Tutorial](https://www.codejava.net/frameworks/hibernate/java-hibernate-jpa-annotations-tutorial-for-beginners)<br/>