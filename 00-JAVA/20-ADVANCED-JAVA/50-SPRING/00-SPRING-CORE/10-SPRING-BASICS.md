![amazon-working-model](amazon-working-model.drawio.svg)
1.  Web Application
	- Application which is available over internet for customer use.
	- Example of Web applications - Zerodha, Zoho, WhatsApp, IRCTC, Amazon, Flipkart, Rapido, Ola, Draw.io, YouTube, LinkedIn etc.
2. Spring Framework
	- Spring Framework is open Source __Enterprise Web Application Development__ framework which will help us to develop an application.
	- Spring Framework is Light Weight, means we add only those dependencies which our project needs.
> 	Before Spring Framework, we have EJB and Struts. Just to write "Hello World", they needed a lot of unnecessary dependencies which our project doesn't need.
	
	Spring Framework has:
	1. Spring Core → Core functionalities (DI, Spring IoC, etc.).
	2. Spring Web → Allow us to create web applications (HTTP requests and responses).
	3. Spring Data → Allow us to interact with databases.
	4. Spring Security → Allow us to secure our system.
	5. Spring AOP →
	6. Spring Cloud →
	7. Spring Batch →
	8. ..... etc

## What is IoC, IoC Container and Bean in Spring Framework?
When we are developing a Java application using Spring Framework then, instead of creating, managing, and nullifying objects by our application, we have handed over this responsibility to Spring, This concept is called as **IoC (Inversion of Control)**.

The part of Spring Framework which is responsible for Object Lifecycle Management is called as **IoC Container**.  IoC Container reads the configuration by using XML (or) Java config (or) annotations, it creates the objects, inject the necessary dependencies and manages their complete lifecycle.
and those objects which lifecycle is managed by this IoC Container is called as **Beans**.

![[Pasted image 20261117234810.png]]



