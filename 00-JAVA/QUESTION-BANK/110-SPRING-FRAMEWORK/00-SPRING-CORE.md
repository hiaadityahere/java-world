1. **What is a Web Application?**
	- Application which is available over internet for customer use.
	- Example of Web applications - Zerodha, Zoho, WhatsApp, IRCTC, Amazon, Flipkart, Rapido, Ola, Draw.io, YouTube, LinkedIn etc.

2. **Define what is a standalone application?**
	
	A **Standalone Application** is an application that can run independently without depending on another application or external application server to execute its core functionality.

	**Example:** A java application running on console.

3. **What is Spring Framework?**
	- Spring Framework is open Source __Enterprise Web Application Development__ framework which will help us to develop an application.
	- Spring Framework is Light Weight, means we add only only those dependencies which our project needs.

4. **Why Spring Framework is considered as a light weight framework?**
	- Spring Framework is considered lightweight because it supports
		- POJO-based development
		- Dependency Injection through IoC container
		- Modular Architecture
		We use only the required modules and dependencies which our project needs and doesn't include entire framework.

5. **Which port does Apache Tomcat use by default for HTTP connections?**

	8080

6. **What is IoC, IoC Container and Bean in Spring Framework?**

	When we are developing a Java application using Spring Framework then, instead of creating, managing, and nullifying objects by our application, we have handed over this responsibility to Spring, This concept is called as <mark>IoC (Inversion of Control)</mark>.

	The part of Spring Framework which is responsible for Object Lifecycle Management is called as <mark>IoC Container</mark>.  IoC Container reads the configuration by using XML (or) Java config (or) annotations, it creates the objects, inject the necessary dependencies and manages their complete lifecycle.
	and those objects which lifecycle is managed by this IoC Container is called as <mark>Beans</mark>.

7. **What are different types of IoC Container in Spring Framework?**

	In Spring Framework, there are two types of IoC Container:
	1. **BeanFactory**
	2. **ApplicationContext**

8. **What is BeanFactory in Spring Framework?**
	- BeanFactory is one of the types of Spring IoC Container. 
	- It is the <mark>root interface of the Spring IoC Container</mark> which is responsible for providing basic bean management and dependency injection functionality.
	- It is the most basic container which gives only basic features.
	- `BeanFactory` uses <mark>lazy loading</mark>.
	- Because of its limited features, `BeanFactory` is rarely used directly in real applications.

9. **What is ApplicationContext in Spring Framework?**
	- `ApplicationContext` is one of the types of Spring IoC Container. 
	- It is a sub-interface of `BeanFactory` which has all the features of `BeanFactory` and it also contains the advanced enterprise-level features like- event publishing, internationalization (messages), resource loading etc.
	- `ApplicationContext` uses eager loading.
	- The implementations of `ApplicationContext` is:
		1. `ClassPathXmlApplicationContext` (**XML-Based**)
		2. `FileSystemXmlApplicationContext` (**XML-Based**)
		3. `AnnotationConfigApplicationContext` (**Java-Based** & **Annotation-Based**)

10. **What is lazy loading and eager loading in Spring IoC Container?**

	**(or)**
	
	**When does Spring create the beans, at startup or when we ask for them?**

	**(or)**

	**What is the difference between how BeanFactory and ApplicationContext load beans?**

	Lazy Loading and Eager Loading are the ways to tell the Spring IoC Container that when to create a bean.

	<mark>Lazy Loading</mark>
	- In Lazy Loading, the IoC Container creates the bean only when it is requested for the first time, for example - by calling `getBean()`. 
	- `BeanFactory` uses lazy loading.
	
		<mark>Advantage</mark>
		- Application startup is faster.
		- Memory saving.
		
		<mark>Disadvantage</mark>
		- Configuration problems are found later, at runtime, when the bean is first requested.

	<mark>Eager Loading</mark>
	- In Eager Loading, the IoC Container immediately creates the bean when the container starts. It does not wait for someone to ask for the beans. 
	- `ApplicationContext` uses eager loading for singleton beans by default.
	
		<mark>Advantage</mark>
		-  Configuration problems (a wrong bean name, a missing dependency) are found at application startup and not at runtime.
	
		<mark>Disadvantage</mark>
		- Application startup is slower.
		- Memory consumption is higher (because all singleton beans are created even if some of them are never used).
	

11. **In how many ways can we configure beans in Spring?**

	There are three ways to configure a bean in Spring:
	1. XML Based
	2. Java Config
	3. Annotation Based

12. **What is Dependency?**

    Dependency means one class object is depending on another class object.
	
	**Example-1** : An `Employee` class object depends on `Address` class object.

	**Example-2**: A `Customer` class object depends on `BankAccount` class object.

	**Example-3**: An `EmployeeDetails` class object depends on `PersonalDetails` class object + `EducationalDetails` class object + `Address` class Object + `LastEmployeeDetails` class Object.

14. **What is Dependency Injection?**

	The process of injecting **dependency object** into **dependent object** is called **Dependency Injection** (DI).

15. **How many types of Dependency Injection are there, and what is the difference between them?**

	We can achieve Dependency Injection using three types- 
	1. Constructor Injection
	2. Setter Injection
	3. Field Injection

| #   | Constructor DI                                                                                                  | Setter DI                                                                                                            | Field DI                                                                                                                                  |
| --- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Constructor DI is used when dependency is mandatory and immutable.                                              | Setter DI is used when dependency is optional and mutable.                                                           | Field DI is used when dependency is optional and mutable, and we want Spring to inject the dependency directly into the instance variable |
| 2   | Constructor DI uses constructor to inject the dependency.                                                       | Setter DI uses setter method to inject the dependency.                                                               | in Field DI, using @Autowired, Spring directly inject the required dependency into the instance variable.                                 |
| 3   | If we are using Constructor DI, a variable can `final`.                                                         | If we are using Setter DI, a variable cannot be declare as `final`.                                                  | If we are using Field DI, a variable cannot be declare as `final`.                                                                        |
| 4   | Unit testing is Easy.                                                                                           | Unit testing is Easy.                                                                                                | Unit testing is comparatively difficult.                                                                                                  |
| 5   | If we are using Constructor DI, then dependencies are provided during object creation                           | If we are using Setter DI, dependencies can be provided after object creation                                        | If we are using Field DI, dependencies are injected by Spring.                                                                            |
| 6   | In Constructor DI, if we don't provide the dependency object then the dependent object creation will be failed. | In Setter DI, if we don't provide the dependency object then the dependent object may remain in an incomplete state. | In Field DI, if we don't provide the dependency object then the Spring will throw an error.                                               |


17. **Can you explain the scenarios where Constructor Injection, Setter Injection, and Field Injection are each the appropriate choice?**
	- **Constructor Injection:** The scenario where dependency is mandatory and immutable, at that time we will be using Constructor DI.
	- **Setter Injection:** The scenario where dependency is optional and mutable, at that time we will be using Setter DI.
	- **Field Injection:** The scenario where dependency is optional and mutable, and we want Spring to inject the dependency directly into the instance variable, at that time we will be using Field DI.

18. **When do we get `NoUniqueBeanDefinitionException` in Spring Framework?**

	(or)

	**What happens when Spring finds multiple beans of the same type in the IoC Container?**
	
	When Spring tries to resolve a dependency or trying to retrieve a bean (`context.getBean(Employee.class)`) by its type and find multiple beans of the same required type present in the Spring IoC Container. in this scenario when spring can not determine which bean should be injected, Spring throws `NoUniqueBeanDefinitionException`.

18. **How can we resolve `NoUniqueBeanDefinitionException`?**

	Spring provides two annotations to resolve this `NoUniqueBeanDefinitionException`.

	Approach 1: Using `@Primary`
	
	Approach 2: Using `@Qualifier`

19. **Why do we use `@Primary`?**
	
	**@Primary** is a class-level or method-level annotation which is used to tell the Spring IoC Container that which bean should be given preference by default for dependency injection when we have multiple beans of the same type.

	means

	If we want to give the facility to the caller in advanced then the person who is defining the bean will use **@Primary**

19. **Why do we use @Qualifier?**

	**@Qualifier** is a field-level, parameter-level or method-level annotation which is used to tell the Spring IoC Container that which specific bean should be injected when we have multiple beans of the same type.

	means

	**@Qualifier** is always used by caller.

20. 