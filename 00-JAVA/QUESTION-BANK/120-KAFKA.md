1. What are ways of communication / How does microservices communicate to each other?

	Two ways:
	1. Synchronous
	2. Asynchronous

2. What is Synchronous way of communication?

	Synchronous is a way of communication where the sender (caller) waits for the response from the receiver before continuing its execution.

	**Example:** Phone call, REST API communication, gRPC, GraphQL

3. What is Asynchronous way of communication?

	Asynchronous is a way of communication where sender (caller) does not wait for an immediate response from the receiver. It is just fire and forget. The sender can continue its execution without waiting for the receiver's response.

	**Example:** Postal Card, Kafka, RabbitMQ

4. Define what is Kafka?

	- Kafka is a messaging system which allows us to establish asynchronous communication between two parties.
	- Kafka is originally build by LinkedIn which works on a **publish-subscribe model** and it allows system to send and receive data **durably** and **efficiently**.

5. Why Kafka Introduced?

	Before Kafka, services like `OrderService` had to communicate directly with `DeliveryService` through synchronous API calls. If `DeliveryService` was slow or unavailable, `OrderService` had to wait or face request failures.

6. Which middleware you are using in your project?

	Kafka

7. Which messaging system you are using in your project?

	Kafka

8. How does Kafka achieve loose coupling?

	Kafka introduced a middleware called **Kafka Cluster**, where the producer publishes messages to Kafka without directly communicating with the consumer and the consumer independently reads and processes messages from Kafka. In this way, Kafka achieves **loose coupling** between producers and consumers.

9. Define what is Topic?
	- A topic is a durable, append-only log of related messages which is identify by a unique name.
	- Think of topics as **labelled logs**, where each label represents a particular category of messages.

	Example:
	- `order-topic` – Stores order-related events.
	- `payment-topic` – Stores payment-related events.
	- `delivery-topic` – Stores delivery-related events.
	
10. What is Retention Period?

	The **Retention Period** is a configured amount of time for which a broker keeps a published messages in a topic and after that they become eligible for deletion based on the retention policy.

	Default Retention Period is 7 days.

11. What is Kafka Cluster?
	- A **Kafka Cluster** is a distributed system which consists of multiple interconnected Kafka brokers that work together as a single logical system to store, manage, and process real-time event streams.
	- It acts as middleware between a Producer and Consumer.

12. What is Broker?

	Within a Cluster an individual server is known as a **Broker** and it is responsible for storing, managing and serving messages.

13. **Why doesn't Kafka immediately delete messages after they have been consumed by a consumer?**

	It is not necessary that once a consumer has consumed a message, no other consumer will need that message later. Kafka keeps messages stored so that other consumers can read them independently. Even the same consumer can re-read messages when required.

	**Example:**

	Suppose `OrderService` publishes an `OrderPlaced` event to `order-topic` in Kafka.
	- `PaymentService` consumes the event from `order-topic` to process payment.    
	- `DeliveryService` consumes the same event from `order-topic` to initiate delivery.
	- `NotificationService` consumes the same event from `order-topic` to send an order confirmation.
14. How do you plan your Kafka Cluster sizing?
	```text
	Orders placed per second = 10,000
	Average message size = 10 KB
	Retention Period = 30 days
	Replication Factor = 3
	
	Step 1: Calculate incloming data per second = 
				
				= 10,000 × 10
				= 100,000 KB/sec
				= 100 MB/sec
				
	Step 2: Calculate incomind data per day
	
				= 100 × 86,400
				= 86,40,000 MB/day
				= 8.64 TB/day
				
	Step 3: Calculate storage for 30 days
	
				= 8.64 × 30
				= 259.2 TB
				
	Step 4: For 3 Replication Factor 
	
				= 259.2 × 3
				= 777.6 TB
				
	Final Storage requirement = 777.6 TB for 30 days.
								≈ 800 TB.
	```

15. What exception does Apache Kafka throw when the replication factor configured for a topic is greater than the number of available brokers in the Kafka cluster?

	`InvalidReplicationFactorException`

16. 