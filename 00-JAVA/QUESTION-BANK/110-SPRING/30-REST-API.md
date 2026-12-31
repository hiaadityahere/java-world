1. **What is Stateless?**

	When the server does not maintain client-specific session information between multiple HTTP requests, and each request contains all the information which is required by the server to process it independently, it is called **Stateless**.

	**Example:** REST API with JWT authentication.

2. **What is Stateful?**

	When the server maintains client-specific session information across multiple HTTP requests and the server uses a session identifier which is knows as `JSESSIONID` to identify the client's session and retrieve previously stored information, it is called **Stateful**.

	**Example:** Session-based authentication using `HttpSession`.

3. **What is REST?**

	- When two independent systems want to communicate with each other, they need a standard approach for exchanging information.
	- For example, my application server, which is developed using Java, wants to communicate with the SBI server, which is developed using `.NET`.
	- Since the both applications use different technologies, we can use REST architectural principles to design APIs which allow them to communicate over HTTP.
	- The data exchanged between these systems is generally represented using formats such as JSON, XML, Avro etc.
	- REST - Representational State Transfer.

4. 