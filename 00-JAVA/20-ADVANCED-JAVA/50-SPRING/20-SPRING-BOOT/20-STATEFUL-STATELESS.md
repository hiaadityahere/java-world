# Stateless
When the server does not maintain client-specific session information between multiple HTTP requests, and each request contains all the information which is required by the server to process it independently, it is called **Stateless**.

**Example:** REST API with JWT authentication.
# Stateful
When the server maintains client-specific session information across multiple HTTP requests and the server uses a session identifier which is knows as `JSESSIONID` to identify the client's session and retrieve previously stored information, it is called **Stateful**.

**Example:** Session-based authentication using `HttpSession`.

![stateless_vs_stateful](./images/stateless_vs_stateful.png)