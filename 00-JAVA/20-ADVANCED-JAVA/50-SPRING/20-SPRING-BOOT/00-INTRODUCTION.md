# Spring Boot
- Spring Boot is an open source framework which is built on top of the Spring Framework.
- In Spring Boot, **Boot** means rapidly initiating. This means that instead of spending time on repetitive setup and configure tasks such as- adding dependencies in pom.xml, creating the project structure, configuring the server, component scanning, Bean Creation, developers can focus more on writing business logic. and Spring Boot automates these setup, configuration, and deployment tasks.
## Advantage
### 1. Auto-configuration
Spring Boot automatically configures our application based on the dependencies available in the classpath. It reduces boilerplate (repetitive) configuration code.

**Example:** When we add `spring-boot-starter-web`, Spring Boot automatically configures the required components for developing a web application, such as Spring MVC and an embedded Tomcat server.
### 2. Standalone Applications
Spring Boot allows us to develop applications which can run independently without depending on any external configured web application server.

**Example:** When we run a Spring Boot application using the `main()` method, it automatically configure and start an embedded web application server that is Tomcat.
### 3. Rapid Development
Spring Boot reduces development time because it provides starter dependencies, auto-configuration and embedded server which allows developers to focus more on business logic.
### 4. Production Ready
Spring Boot provides production-ready features such as- Spring Boot Actuator which helps to monitor, manage and maintain applications.
### 5. Opinionated Defaults
Spring Boot provides predefined configurations and default settings based on commonly followed development practices. Developers don't need to configure everything manually but they can override these default settings whenever required.

**Example:** `@SpringBootApplication` scans for Spring components (such as `@Component`, `@Service`, and `@Repository`) in the package where the main application class is located and its subpackages. Whenever required, We can override this default setting using `scanBasePackages`.
### Dependency Management
Spring Boot simplifies dependency management through Starter dependencies and its dependency management mechanism. It removed the need of writing the compatible version manually.

| #   | Spring Framework                                                                                                                                                                                                      | Spring Boot                                                                                |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 1   | Spring Framework is open source, light weight and flexible **Enterprise Web Application Development** framework which will help us to develop an application.                                                         | Spring Boot is an open source framework which is built on top of the Spring Framework.     |
| 2   | In Spring F/W, we spend a lot of time on repetitive setup and configure tasks such as- adding dependencies in pom.xml, creating the project structure, configuring the server, component scanning, Bean Creation etc. | Spring Boot automates these setup, configuration, and deployment tasks.                    |
| 3   | Since Spring F/W is flexible and flexibility brings a lot of customization which beginners may find it hard to set up.                                                                                                | Since Spring Boot simplifies initial setup which automatically becomes beginner -friendly. |


**Q] What is Spring Boot Actuator?**

Actuator is a powerful module which helps to monitor, manage and maintain applications. It collects and exposes application-related information, such as application health, memory usage, CPU utilization and other metrics through various endpoints.

**Q] What is the default embedded server in Spring Boot, and how can you change it?**

In Spring Boot, the default embedded server is Apache Tomcat which is included automatically when we add `spring-boot-starter-web`. 

We can change the embedded server by excluding the Tomcat dependency using the `exclusions` tag in `pom.xml` and adding the dependency of another embedded server, such as Jetty or Undertow.

```xml
<dependencies>

	<!-- Spring MVC with Tomcat excluded -->
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-webmvc</artifactId>
		<exclusions>
			<exclusion>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-tomcat</artifactId>
			</exclusion>
		</exclusions>
	</dependency>

	<!-- Jetty as the embedded web server -->
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-jetty</artifactId>
	</dependency>

</dependencies>
```

# Convention over Configuration
Convention over configuration is one of the central concepts of Spring Boot which provides sensible default conventions so that developers don't have to configure everything manually. What developers can is - to provide only those configuration which they want to override the defaults.

**Example 1:** Just add the right starter dependency and Spring Boot does the rest.

**Example 2:** Spring Boot automatically scans components from the package which contains main class and it scans its subpackages also without any manual intervention.

**Example 3:** If we include a DB dependency and provide database connection details in `application.properties` then Spring Boot automatically create a Data Source.

# Spring Boot Starters
Spring Boot Starters are predefined dependency packages which groups commonly required libraries for a particular functionality. So instead of adding multiple dependencies individually and worrying about their compatible versions, developers can simply add the appropriate starter dependency.

**Advantage:**
- Avoid version conflict
- Speed up development

## Types of Starters in Spring Boot:
#### 1. Web and API Development
- **spring-boot-starter-web** - Traditional Spring MVC
#### 2. Database Access
- **spring-boot-starter-data-jpa** - For JPA/Hibernate
- **spring-boot-starter-jdbc** - For basic JDBC
- **spring-boot-starter-data-mongodb** - MongoDB Support
#### 3. Security
- **spring-boot-starter-security** - Adds login, authentication etc.
#### 4. Templating / View Engines
- **spring-boot-starter-thymeleaf** - Thymeleaf
#### 5. Testing
- **spring-boot-starter-test** - JUnit, Mockito etc.
# What is `@SpringBootApplication`?
- `@SpringBootApplication` is a meta-annotation which is applied on the main class of a spring Boot application. 
- This annotation is a combination of `@SpringBootConfiguration`, `@EnableAutoConfiguration`and `@ComponentScan`.
1. `@SpringBootConfiguration`

	`@SpringBootConfiguration` annotation is an advanced version of `@Configuration` which is used to tell spring boot that this class is a source of bean definitions.

2. `@EnableAutoConfiguration`

	`@EnableAutoConfiguration` annotation is used to tell spring boot to automatically configures our application based on the dependencies available in the classpath.

3. `@ComponentScan`

	`@ComponentScan` is used to tell spring boot that scan the mentioned package and its subpackages for the class which is annotated with `@Component`, `@Service`, `@Repository`, `@Controller` etc. and register their objects as a bean.

**Q]** **How can we disable a specific auto-configuration class in Spring Boot?**

We can exclude specific auto-configuration classes from being loaded by Spring Boot using the `exclude` attribute of the `@SpringBootApplication` annotation.

Example:
```java
@SpringBootApplication(
    exclude = {SecurityAutoConfiguration.class}
)
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

**Q]** **Why would you disable a specific auto-configuration class in Spring Boot?**

There can be multiple reasons:

1. When Spring Boot automatically configures components that are not required by our application.
2. When the default auto-configuration conflicts with our custom configuration.
3. When we want to configure a particular component manually instead of relying on Spring Boot's default configuration.
## Spring Initializer
Spring Initializer is a Spring Boot project-generation tool which helps developers generate a ready-to-import Maven or Gradle project with the required project structure and build configuration based on the selected dependencies and project settings.

Hosted at: https://start.spring.io/

## Properties
Spring Boot supports two commonly used configuration file formats:
1. `application.properties`
	- `application.properties` is a configuration file where we define values for application-specific properties which we should not hardcode in our source code. For example, server configuration, database connectivity, logging levels, etc.
	- stores properties in **key : value** pair.
		```properties
		# Spring Boot Configuration
		spring.application.name=product-service
		server.port=8081
		
		# Database Configuration
		spring.datasource.url=jdbc:mysql://localhost:3306/product_db
		spring.datasource.username=root
		spring.datasource.password=root
		spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
		
		# Hibernate / JPA Configuration
		spring.jpa.hibernate.ddl-auto=update
		spring.jpa.show-sql=true
		spring.jpa.properties.hibernate.format_sql=true
		spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
		```

2. `application.yml`

	The purpose of `application.yml` is same as `application.properties` but it supports hierarchical structure and uses indentation to represent nested properties.
	```yml
	spring:
	  application:
	    name: product-service
	
	  datasource:
	    url: jdbc:mysql://localhost:3306/product_db
	    username: root
	    password: root
	    driver-class-name: com.mysql.cj.jdbc.Driver
	
	  jpa:
	    hibernate:
	      ddl-auto: update
	    show-sql: true
	    properties:
	      hibernate:
	        format_sql: true
	    database-platform: org.hibernate.dialect.MySQLDialect
	
	server:
	  port: 8081
	```
# Profiles
- A **Spring Profile** is a feature of Spring Boot that helps us to define and manage environment-specific configurations for different environments such as development, testing, and production.
- We can create separate profiles with meaningful names by creating configuration files like `application-dev.properties`, `application-qa.properties`, `application-test.properties`, and `application-prod.properties`.

**Q]** How can we active the required profile ?

Option-1 : In `application.properties`
	![spring-boot-profile](./images/spring-boot-profile.png)

Option-2 : As command-line argument:

`java -jar app.jar --spring.profiles.active=prod`

Option-3 : As environment variable: `SPRING_PROFILES_ACTIVE=dev`
