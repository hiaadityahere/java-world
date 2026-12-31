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

	

7. 