# What is Front Controller (or) `DispatcherServlet` (or) `web.xml`?
- Front Controller is a design pattern which is implemented by `DispatcherServlet`. The `DispatcherServlet` class, with the help of `HandlerMapping`, knows that for all particular actions (means client requests) which controller class or method should be called.
- It acts as the entry point of Spring MVC web application.
- In our application, we need to configure the Front Controller so that all the requests must hit Front Controller class first.
Go to src/main/webapp/WEB-INF and open web.xml

```xml
<!DOCTYPE web-app PUBLIC
 "-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN"
 "http://java.sun.com/dtd/web-app_2_3.dtd" >

<web-app>
	<display-name>Archetype Created Web Application</display-name>
	
	<servlet>
		<servlet-name>pnr-checker</servlet-name>
		<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
	</servlet>


	<servlet-mapping>
		<servlet-name>pnr-checker</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>

</web-app>
```
## Controller Class
Controller is the first class inside our backend which will be called when a user send request.
To make a class as controller class, first we will write a class and annotate it with `@Controller` and in this way we will Spring Framework that this is our controller class.
