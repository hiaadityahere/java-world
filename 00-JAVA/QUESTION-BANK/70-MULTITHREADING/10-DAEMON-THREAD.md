1. **What is a daemon thread?

	- The thread which is executing in the background to provide support for non-Daemon threads (user-Threads) are called **Daemon Threads**.  
	- Example - Garbage Collector : JVM uses GC to destroy the unreachable objects and reclaim the memory.
	- The nature of `[main]` thread is non-daemon by default. and for all the remaining threads, the nature is inherited from parent thread to child thread means:
		- if a parent thread is daemon, then the child thread is also daemon.
		- If a parent thread is not daemon, then the child thread is also not daemon.
	- JVM terminates after all non-daemon threads have completed their execution. but it never waits for daemon threads to complete their execution.

2. Difference between Daemon Thread and User Thread in Java.

| #   | Daemon Thread                                                                                                                           | User Thread (Non-Daemon Thread)                                                 |
| --- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1.  | The thread which is executing in the background to provide support for non-Daemon threads (user-Threads) are called **Daemon Threads**. | A User thread is used for performing application task and business logic.       |
| 2   | JVM terminates even if daemon thread has not completed their execution.                                                                 | JVM terminates only after all non-daemon threads have completed their execution |
| 3   | Example: Garbage Collector thread.                                                                                                      | Example: Main thread and worker threads (user threads)                          |


3. Is it possible to change the daemon nature of the `[main]` thread in Java?

	- We know that the nature of  [main] thread is non-daemon by default. 
	- Since the [main] thread is created and started by the JVM before invoking the `main()` method and We cannot change its daemon nature  from within the `main()` method.
	- Because we can only set the daemon nature of a thread only before starting it. 
	- If we try to change its daemon nature after it has started, we will get an `IllegalThreadStateException`

4. How to create a Daemon Thread?

	We can use `setDaemon(true)` method on a thread to make it a Daemon Thread.

5. What happens when all User Threads (non-daemon Thread) finish execution?

	- JVM terminates after all non-daemon threads have completed their execution. but it never waits for daemon threads to complete their execution. 
	- It is possible that a daemon thread has half completed its execution and meanwhile all the worker threads (non-daemon threads) and the main thread have completed their execution. in this scenario, JVM terminates without waiting for the daemon thread to complete.

6. Can we change the daemon nature of a thread after starting it?

	No, we cannot change the daemon nature of a thread after starting it and if we try to do so then JVM will throw `IllegalThreadStateException`.