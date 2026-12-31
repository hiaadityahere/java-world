1. What is Spring Boot?

	- Spring Boot is an open source framework which is built on top of the Spring Framework.
	- In Spring Boot, **Boot** means rapidly initiating. This means that instead of spending time on repetitive setup and configure tasks such as- adding dependencies in pom.xml, creating the project structure, configuring the server, component scanning, Bean Creation, developers can focus more on writing business logic. and Spring Boot automates these setup, configuration, and deployment tasks.

2. What are some of the advantages of using Spring Boot?

	1. Auto-configuration
	2. Standalone Applications
	3. Rapid Development
	4. Production Ready
	5. Opinionated Defaults

3. What do you mean by Opinionated Defaults?

	Spring Boot provides predefined configurations and default settings based on commonly followed development practices. Developers don't need to configure everything manually but they can override these default settings whenever required.

	**Example:** `@SpringBootApplication` scans for Spring components (such as `@Component`, `@Service`, and `@Repository`) in the package where the main application class is located and its subpackages. Whenever required, We can override this default setting using `scanBasePackages`.

4. What is the difference between Spring Framework and Spring Boot?

| #   | Spring Framework                                                                                                                                                                                                      | Spring Boot                                                                                |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 1   | Spring Framework is open source, light weight and flexible **Enterprise Web Application Development** framework which will help us to develop an application.                                                         | Spring Boot is an open source framework which is built on top of the Spring Framework.     |
| 2   | In Spring F/W, we spend a lot of time on repetitive setup and configure tasks such as- adding dependencies in pom.xml, creating the project structure, configuring the server, component scanning, Bean Creation etc. | Spring Boot automates these setup, configuration, and deployment tasks.                    |
| 3   | Since Spring F/W is flexible and flexibility brings a lot of customization which beginners may find it hard to set up.                                                                                                | Since Spring Boot simplifies initial setup which automatically becomes beginner -friendly. |

5. **What is Spring Boot Actuator?**

	Actuator is a powerful module which helps to monitor, manage and maintain applications. It collects and exposes application-related information, such as application health, memory usage, CPU utilization and other metrics through various endpoints.

6. **What is the default embedded server in Spring Boot, and how can you change it?**

	In Spring Boot, the default embedded server is Apache Tomcat which is included automatically when we add `spring-boot-starter-web`. 

	We can change the embedded server by excluding the Tomcat dependency using the `exclusions` tag in `pom.xml` and adding the dependency of another embedded server, such as Jetty or Undertow.

7. What is Convention over Configuration?

	Convention over configuration is one of the central concepts of Spring Boot which provides sensible default conventions so that developers don't have to configure everything manually. What developers can is - to provide only those configuration which they want to override the defaults.

	**Example 1:** Just add the right starter dependency and Spring Boot does the rest.

	**Example 2:** `@SpringBootApplication` scans for Spring components (such as `@Component`, `@Service`, and `@Repository`) in the package where the main application class is located and its subpackages. Whenever required, We can override this default setting using `scanBasePackages`.

	**Example 3:** If we include a DB dependency and provide database connection details in `application.properties` then Spring Boot automatically create a Data Source.

8. What is Spring Boot Starters?

	Spring Boot Starters are predefined dependency packages which groups commonly required libraries for a particular functionality. So instead of adding multiple dependencies individually and worrying about their compatible versions, developers can simply add the appropriate starter dependency.

	**Advantage:**
	- Avoid version conflict
	- Speed up development

9. What are some types of Starters in Spring Boot?

	1. For **Web and API Development**, Spring Boot has **spring-boot-starter-web**.
	2. For **Database Access**, Spring Boot has **spring-boot-starter-data-jpa**, **spring-boot-starter-jdbc**, **spring-boot-starter-data-mongodb** etc.
	3. For **Security**, Spring Boot has **spring-boot-starter-security**.
	4. For **Templating / View Engines**, Spring Boot has **spring-boot-starter-thymeleaf**
	5. For **Testing**, Spring Boot has **spring-boot-starter-test**.

10. What is `@SpringBootApplication`?

	- `@SpringBootApplication` is a meta-annotation which is applied on the main class of a spring Boot application. 
	- This annotation is a combination of `@SpringBootConfiguration`, `@EnableAutoConfiguration`and `@ComponentScan`.

	1. `@SpringBootConfiguration`

		`@SpringBootConfiguration` annotation is an advanced version of `@Configuration` which is used to tell spring boot that this class is a source of bean definitions.	
	
	2. `@EnableAutoConfiguration`

		`@EnableAutoConfiguration` annotation is used to tell spring boot to automatically configures our application based on the dependencies available in the classpath.	
	
	3. `@ComponentScan`

		`@ComponentScan` is used to tell spring boot that scan the mentioned package and its subpackages for the class which is annotated with `@Component`, `@Service`, `@Repository`, `@Controller` etc. and register their objects as a bean.
11. **How can we disable a specific auto-configuration class in Spring Boot?**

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

12. **Why would you disable a specific auto-configuration class in Spring Boot?**

	There can be multiple reasons:
	1. When Spring Boot automatically configures components that are not required by our application.
	2. When the default auto-configuration conflicts with our custom configuration.
	3. When we want to configure a particular component manually instead of relying on Spring Boot's default configuration.

13. What is Spring Profile?
	- A **Spring Profile** is a feature of Spring Boot that helps us to define and manage environment-specific configurations for different environments such as development, testing, and production.
	- We can create separate profiles with meaningful names by creating configuration files like `application-dev.properties`, `application-qa.properties`, `application-test.properties`, and `application-prod.properties`.
	- We can active the required profile by three-ways:
	1. **using `application.properties`:** `spring.profile.active=dev`
	2. **using cmd-line argument:** `java -jar app.jar --spring.profiles.active=prod`
	3. **using environment variable :** `SPRING_PROFILES_ACTIVE=dev`

14. 