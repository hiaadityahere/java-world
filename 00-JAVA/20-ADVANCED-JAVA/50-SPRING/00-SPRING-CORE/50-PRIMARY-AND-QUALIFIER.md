# When do we get `NoUniqueBeanDefinitionException` in Spring Framework?
When Spring tries to resolve a dependency or trying to retrieve a bean (`context.getBean(Employee.class)`) by its type and find multiple beans of the same required type present in the Spring IoC Container. in this scenario when spring can not determine which bean should be injected, Spring throws `NoUniqueBeanDefinitionException`.
# How can we resolve `NoUniqueBeanDefinitionException`?
Spring provides two annotations to resolve this `NoUniqueBeanDefinitionException`.

Approach 1: Using `@Primary`
Approach 2: Using `@Qualifier`


## 2. `@Qualifier`
- **@Qualifier** is a field-level, parameter-level or method-level annotation which is used to tell the Spring IoC Container that which specific bean should be injected when we have multiple beans of the same type. (means)
- **@Qualifier** is always used by caller.
## 1. @Primary
- **@Primary** is a class-level or method-level annotation which is used to tell the Spring IoC Container that which bean should be given preference by default for dependency injection when we have multiple beans of the same type. (means)
- If we want to give the facility to the caller in advanced then the person who is defining the bean will use **@Primary**.

If we want to give the facility to the caller in advanced then the person who is defining the bean will use @Primary

if in the bean definition, primary as well as qualifier is used then qualifier will take the priority.

Cyclic Dependency