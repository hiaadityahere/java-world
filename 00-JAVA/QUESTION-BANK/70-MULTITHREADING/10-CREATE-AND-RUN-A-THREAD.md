1. **How do you create your own thread?**

	We can define a Thread in the following two ways:
	1. By extending `Thread` class
	2. By implementing `Runnable` interface
	![define-a-thread](./images/define-a-thread.drawio.svg)

2. **Explain how to create a thread by extending the Thread class.**

	1. Create a class that extends the `Thread` class.
	2. Override the `run()` method of the `Thread` class.
	3. Inside the **`run()`** method, write the task/code that the thread will execute.
	4. Create an instance of the class that extends the `Thread` class.
	5. Call the `start()` method on the Thread object to start a new thread.

3. **Explain how to create a thread by implementing the Runnable interface.**

	1. Create a class that implements the `Runnable` interface.
	2. override the `run()` method of the `Runnable` interface.
	3. Inside the run() method, write the task/code that the thread will execute.
	4. Create an instance of the class that implemented `Runnable` interface.
	5. Pass the **Runnable** object to the **Thread** class constructor.
	6. Call the start() method on the Thread object to start a new thread.

4. **Which way is better for creating a thread: extending `Thread` class or implementing `Runnable` interface?**

	We can create a Thread in two ways:
	1. By extending `Thread` class
	2. By implementing `Runnable` interface

	- In the first approach where we create a thread by extending the `Thread` class. 
	- We know that Java does not support multiple inheritance. therefore, if a class extends the `Thread` class then there is no chance that it will extend any other class as well. and as a result, we miss the inheritance benefit.

	- In the second approach where we create a thread by implementing the Runnable interface. 
	- We know that a class implements an interface and at the same time it extends other class as well. and and a result, we don't miss the inheritance benefit. 

	That's why By implementing `Runnable` interface approach is recommended over extending the `Thread` class.

5. What is the difference between the `Thread` class and the `Runnable` interface?	

| #   | `Thread` class                                                                                                                                                                                                                                                                                                      | `Runnable` interface                                                                                                                                                                                                                                 |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `Thread` is a class which is written inside `java.lang` package.                                                                                                                                                                                                                                                    | `Runnable` is a functional interface which is written inside `java.lang` package.                                                                                                                                                                    |
| 2   | In this approach where we create a thread by extending the `Thread` class. <br><br>We know that Java does not support multiple inheritance. therefore, if a class extends the `Thread` class then there is no chance that it will extend any other class as well. and as a result, we miss the inheritance benefit. | In this approach where we create a thread by implementing the Runnable interface. <br><br>We know that a class implements an interface and at the same time it extends other class as well. and and a result, we don't miss the inheritance benefit. |

6. Can we create a thread without extending the `Thread` class or implementing the `Runnable` interface?

	Yes, By using `Callable` or by using ExecutorService framework.

7. What is the difference between `start()` and `run()`?

| #   | `start()` method                                                                                                                                                                                                                                                                                                                                      | `run()` method                                                                                                                            |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `start()` method is responsible for creating and starting a thread.                                                                                                                                                                                                                                                                                   | `run()` method is responsible for defining the task which is to be executed.                                                              |
| 2   | if we call the `start()` method on a thread object then:<br><br>1. JVM creates a new thread.<br>2. The newly created thread is scheduled for execution by the Thread Scheduler.<br>3. When this thread gets the CPU time, it invokes the `run()` method.<br>4. Once the `run()` method is completed its execution, the new thread will be terminated. | if we directly call `run()` method then `run()` method will be invoked like a normal method and will not create a new thread.             |
| 3   | on a same Thread object, we cannot call `start()` method more than one time and if we try to do so then we will get `IllegalThreadStateException`.                                                                                                                                                                                                    | on a same Thread object, we can call `run()` method multiple times because invoking `run()` method is considered as a normal method call. |
|     |                                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                           |

8. Can we call the `run()` method directly without calling `start()`?

	- if we directly call `run()` method then `run()` method will be invoked like a normal method and will not create a new thread.
	- But if we call the `start()` method on a thread object then:
		1. JVM creates a new thread.
		2. The newly created thread is scheduled for execution by the Thread Scheduler.
		3. When this thread gets the CPU time, it invokes the `run()` method.
		4. Once the `run()` method is completed its execution, the new thread will be terminated.

9. What happens internally when we call the `start()` method on a thread object?

	when we call the `start()` method on a thread object then:
	1. JVM creates a new thread.
	2. The newly created thread is scheduled for execution by the Thread Scheduler.
	3. When this thread gets the CPU time, it invokes the `run()` method.
	4. Once the `run()` method is completed its execution, the new thread will be terminated.

10. What happens if we call the `start()` method twice on the same Thread object?

	or

	Can we restart a thread after it has completed its execution?
	
	If we call the `start()` method twice on the same Thread object, JVM throws an `IllegalThreadStateException`.

11. Can we call the `run()` method multiple times on the same Thread object?

	on a same Thread object, we can call `run()` method multiple times because invoking `run()` method is considered as a normal method call.

12. Can we override the `start()` method of the `Thread` class?

	Yes, we can override the `start()` method of the `Thread` class.
	- There are two scenario:
		1. If we override`start()` method without calling `super.start()` then the overridden method executes like a normal method and no new thread will be created.
		2. If we override`start()` method and call `super.start()` then parent class `start()` method will executed then a new thread will be created which will invoke the `run()` method.

13. What happens if we don't override the `run()` method?

	If we don't override the `run()` method of the `Thread` class, then the default implementation of the `run()` method gets executed and The default implementation of `run()` does not perform any task.

14. 