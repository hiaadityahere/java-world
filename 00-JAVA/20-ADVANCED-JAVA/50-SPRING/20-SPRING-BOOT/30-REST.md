When two independent systems want to communicate with each other, they need a standard approach for exchanging information.

For example, my application server, which is developed using Java, wants to communicate with the SBI server, which is developed using `.NET`.

Since the both applications use different technologies, we can use REST architectural principles to design APIs which allow them to communicate over HTTP.

The data exchanged between these systems is generally represented using formats such as JSON, XML, Avro.

REST - Representational State Transfer.

- **Representational** means data represents in a form of JSON, Avro or XML which does not depend on any technology.
- **State** means current situation of data
- **Transfer** means exchanging data between two independent systems (client to server, server to server, producer to consumer).

