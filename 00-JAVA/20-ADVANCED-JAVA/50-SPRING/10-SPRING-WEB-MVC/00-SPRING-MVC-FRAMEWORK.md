# Framework
A Framework is a pre-defined structure of code which provides reusable components and functionalities and a standard way of developing applications, so that developers do not have to write everything from scratch. Instead, they can focus on implementing business logic.
## Spring MVC Framework
Spring MVC is a **web framework** which follows **Model-View-Controller** (MVC) design pattern to develop web applications.

Spring MVC separates an application into three main components:
1. **Model:** handle application data.
2. **View:** handle the presentation of data to the user.
3. **Controller:** Controller is the first class inside our backend which will be called when a user send request.
	
	To make a class as controller class, first we will write a class and annotate it with `@Controller` and in this way we will Spring Framework that this is our controller class.