1. <mark>@Configuration</mark>
	
	**@Configuration** is a class level annotation which is used to tell the Spring IoC Container that this class is source of bean definition.

2. <mark>@Bean</mark>
	
	**@Bean** is a method-level annotation which is used to tell the Spring IoC Container to manage the object which is returned by that method.

3. <mark>@Component</mark>

	**@Component** is a class-level annotation which is used to tell the Spring IoC Container that register its object as a bean and detect the class during component scan.

4. <mark>@ComponentScan (basePackages = "com.flipkart")</mark>

	**@ComponentScan (basePackages = "com.flipkart")** is a class-level annotation which is used to tell the Spring IoC Container that scan the mentioned package and its subpackages for the class which is annotated with `@Component` and register their objects as a bean.

5. <mark>@Qualifier</mark>
	
	**@Qualifier** is a field-level, parameter-level or method-level annotation which is used to tell the Spring IoC Container that which specific bean should be injected when we have multiple beans of the same type.

6. <mark>@Primary</mark>
	
	**@Primary** is a class-level or method-level annotation which is used to tell the Spring IoC Container that which bean should be given preference by default for dependency injection when we have multiple beans of the same type.

7. <mark>@Autowired</mark>

	`@Autowired` is a field-level, constructor-level, or method-level annotation which is used to tell the Spring IoC Container that automatically identify and inject the required dependency into a bean.

8. <mark>@Scope</mark>

	**@Scope** is a class-level or method-level annotation which is used to tell the Spring IoC Container what scope or lifecycle a bean should have, such as Singleton, Prototype, Request, or Session.

9. <mark>@SpringBootApplication</mark>

	`@SpringBootApplication` is a meta-annotation which is applied on the main class of a spring Boot application. 

	This annotation is a combination of `@SpringBootConfiguration`, `@EnableAutoConfiguration`and `@ComponentScan`.

	1. `@SpringBootConfiguration`

		`@SpringBootConfiguration` annotation is an advanced version of `@Configuration` which is used to tell spring boot that this class is a source of bean definitions.	
	
	2. `@EnableAutoConfiguration`

		`@EnableAutoConfiguration` annotation is used to tell spring boot to automatically configures our application based on the dependencies available in the classpath.	
	
	3. `@ComponentScan`

		`@ComponentScan` is used to tell spring boot that scan the mentioned package and its subpackages for the class which is annotated with `@Component`, `@Service`, `@Repository`, `@Controller` etc. and register their objects as a bean.	

10. <mark>@RequestBody</mark>

	- `@RequestBody` is a parameter-level annotation which is used to tell Spring MVC to read the HTTP request body and convert the incoming data (usually JSON or XML) into a Java object using an `HttpMessageConverter`.
	- It is commonly used in REST APIs for creating and updating resources.
	- Example: Receiving employee registration details such as name, email, department, and salary in JSON format.

11. <mark>@RestController</mark>

	- `@RestController` is a class-level annotation which is used to tell Spring MVC that this class will handle HTTP requests and return the response directly as data (in JSON or XML) instead of resolving a view.
	- It is a combination of `@Controller` and `@ResponseBody`.
	- It is commonly used to develop RESTful web services and REST APIs.

12. <mark>@RequestMapping</mark>

	- `@RequestMapping` is a class-level or method-level annotation which is used to tell Spring MVC to map incoming HTTP requests to the corresponding controller class or handler method based on the specified URL path and HTTP request properties.
	- It can be used to map requests based on HTTP methods such as GET, POST, PUT, DELETE, etc.

13. 