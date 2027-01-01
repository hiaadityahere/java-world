When two independent systems want to communicate with each other, they need a standard approach for exchanging information.

For example, my application server, which is developed using Java, wants to communicate with the SBI server, which is developed using `.NET`.

Since the both applications use different technologies, we can use REST architectural principles to design APIs which allow them to communicate over HTTP.

The data exchanged between these systems is generally represented using formats such as JSON, XML, Avro.

REST - Representational State Transfer.

- **Representational** means data represents in a form of JSON, Avro or XML which does not depend on any technology.
- **State** means current situation of data
- **Transfer** means exchanging data between two independent systems (client to server, server to server, producer to consumer).

---
1. `@RequestBody`
	- `@RequestBody` is a parameter-level annotation which is used to tell Spring MVC to read the HTTP request body and convert the incoming data (usually JSON or XML) into a Java object using an `HttpMessageConverter`.
	- It is commonly used in REST APIs for creating and updating resources.
	- Example: Receiving employee registration details such as name, email, department, and salary in JSON format.

2. `@RestController`
	- `@RestController` is a class-level annotation which is used to tell Spring MVC that this class will handle HTTP requests and return the response directly as data (in JSON or XML) instead of resolving a view.
	- It is a combination of `@Controller` and `@ResponseBody`.
	- It is commonly used to develop RESTful web services and REST APIs.

3. `@RequestMapping`
	- `@RequestMapping` is a class-level or method-level annotation which is used to tell Spring MVC to map incoming HTTP requests to the corresponding controller class or handler method based on the specified URL path and HTTP request properties.
	
	- It can be used to map requests based on HTTP methods such as GET, POST, PUT, DELETE, etc.