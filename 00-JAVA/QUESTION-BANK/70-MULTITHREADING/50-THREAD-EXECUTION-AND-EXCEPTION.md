1. What happens if an exception occurs inside the `run()` method?

	When an exception occurs inside the `run()`method of a thread and it is not handled, then the JVM's uncaught exception handler handles that exception and prints the exception details along with the stack trace. and the thread where the exception occurred, it will terminate abruptly and enters into the TERMINATED state.

2. If one thread throws an exception, will it affect the execution of other threads?

	- When an exception occurs inside the `run()`method of a thread and it is not handled, then the JVM's uncaught exception handler handles that exception and prints the exception details along with the stack trace. and the thread where the exception occurred, it will terminate abruptly and enters into the TERMINATED state.
	- while the other thread continue their execution independently without being affected by that exception.

3. Can we stop a thread once it has started executing?

	Yes, we can stop a thread once it has started executing. we can use `stop()` method but `stop()` method is deprecated and unsafe.

	The recommended approach is by using a shared flag or interruption.

4. How can we interrupt a running thread? 

	or

	What is the purpose of `interrupt()` method ?

	We can interrupt a running thread by using the `interrupt()` method. 
	- The `interrupt()` method is used to send an interruption request to the target thread.
	- The target thread can check its interruption status by using `isInterrupted()` method  and responds accordingly. The `interrupt()` method does not forcibly terminate the thread.
	- If the target thread is in `WAITING` or `TIMED_WAITING` state then calling `interrupt()` method gives `InterruptedException`.

5. 