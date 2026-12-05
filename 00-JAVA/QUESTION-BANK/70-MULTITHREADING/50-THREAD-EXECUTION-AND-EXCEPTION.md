1. What happens if an exception occurs inside the `run()` method?

	When an exception occurs inside the `run()`method of a thread and it is not handled, then the JVM's uncaught exception handler handles that exception and prints the exception details along with the stack trace. and the thread where the exception occurred, it will terminate abruptly and enters into the TERMINATED state.

2. If one thread throws an exception, will it affect the execution of other threads?



3. 