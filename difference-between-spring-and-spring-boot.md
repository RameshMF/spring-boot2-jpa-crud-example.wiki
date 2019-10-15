In this article, we will discuss the differences between the standard Spring framework and Spring Boot.

We'll focus on and discuss how the modules of Spring framework, like spring MVC and spring Security, differ when used in Spring applications versus when used with Spring Boot applications.

# What is Spring?
The Spring Framework is a Java platform that provides comprehensive infrastructure support for developing Java applications. Spring handles the infrastructure so application developers can focus on your application.

Spring framework provides nice features like Dependency Injection or IOC and AOP. With DI or IOC, we can develop loosely coupled applications. And loosely-coupled applications can be easily unit tested.

Spring framework provides out of the box modules like:

* Spring JDBC
* Spring MVC
* Spring Security
* Spring AOP
* Spring ORM
* Spring Test

These modules can drastically reduce the development time of an application.
For example, you need much less code to use a JDBCTemplate or a JMSTemplate compared to traditional JDBC or JMS.
# What is Spring Boot?
Spring Boot is basically an extension of the Spring framework which eliminated the boilerplate configurations required for setting up a Spring application.


Here are just a few of the features in Spring Boot:

* Opinionated ‘starter' dependencies to simplify build and application configuration
* Embedded server to avoid complexity in application deployment
* Metrics, Helth check, and externalized configuration
* Automatic config for Spring functionality – whenever possible

# Maven Dependencies
Minimum dependencies required to create a web application using the Spring framework:
```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-web</artifactId>
    <version>5.2.0.RELEASE</version>
</dependency>
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-webmvc</artifactId>
    <version>5.2.0.RELEASE</version>
</dependency>
```
Unlike Spring, Spring Boot requires only one dependency to get a web application up and running:

1
2
3
4
5
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>2.0.5.RELEASE</version>
</dependency>