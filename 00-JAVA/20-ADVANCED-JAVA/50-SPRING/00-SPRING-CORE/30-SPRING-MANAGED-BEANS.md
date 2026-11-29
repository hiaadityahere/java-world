Ways to create Spring managed Beans:
1. XML Based Configuration
2. Java Based Configuration
3. Annotation Based Configuration
## 1. XML Based Configuration
- XML Based Configuration is suitable if the project is XML-based (legacy project).
- XML Based Configuration gives a lot of customization.
## 2. Java Based Configuration
- Java Based Configuration gives better control over bean.
### 1. @Configuration
**@Configuration** is a class level annotation which is used to tells the Spring IoC Container that this class is source of bean definition.
#### Common attributes for @Configuration are:

| #   | attribute name   | usage                           |                                |
| --- | ---------------- | ------------------------------- | ------------------------------ |
| 1   | value            | name of the configuration class | @configuration("springConfig") |
| 2   | proxyBeanMethods |                                 |                                |

### 2. @Bean
**@Bean** is a method-level annotation which is used to tell the Spring IoC Container to manage the object which is returned by that method.
#### Common attributes for @Bean are:

| #   | attribute name    | usage |     |
| --- | ----------------- | ----- | --- |
| 1   | name              |       |     |
| 2   | value             |       |     |
| 3   | autowireCandidate |       |     |
| 4   | defaultCandidate  |       |     |
| 5   | initMethod        |       |     |
| 6   | destroyMethod     |       |     |
## 3. Annotation Based Configuration
- Annotation Based Configuration modern Spring application.
- Less boilerplate & quicker setup.

**Disadvantage**
1. Functionality is hard to test.
### 1. @Component
**@Component** is a class-level annotation which is used to tell the Spring IoC Container that register its object as a bean and detect the class during component scan.
### 2. @ComponentScan (basePackages = "com.flipkart")
**@ComponentScan (basePackages = "com.flipkart")** is a class-level annotation which is used to tell the Spring IoC Container that scan the mentioned package and its subpackages for the class which is annotated with `@Component` and register their objects as a bean.

