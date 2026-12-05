1. **How do you create your own thread?**

	We can define a Thread in the following two ways:
	1. By extending `Thread` class
	2. By implementing `Runnable` interface
	![define-a-thread](define-a-thread.drawio.svg)

2. **Explain how to create a thread by extending the Thread class.**

	1. Create a class that extends the `Thread` class.
	2. Override the `run()` method of the `Thread` class.
	3. Inside the **`run()`** method, write the task/code that the thread will execute.
	4. Create an instance of the class that extends the `Thread` class.
	5. Call the `start()` method on the Thread object to start a new thread.

3. **Explain how to create a thread by implementing the Runnable interface.**



4. 