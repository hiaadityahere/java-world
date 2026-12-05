## 1. Threading basics
1. **What is a thread in Java?**
	 - Within a process, <mark>a smallest unit of execution</mark> is called a **Thread**.
	 - Within a process, Threads share process's memory space and system resources.
	 - In Java, every program has at least one Thread: the **`main` thread**.
2. **What is the difference between a process, a thread?**

| #   | `Process`                                                                                  | `Thread`                                                                                  |
| --- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| 1   | A program under execution is called a **Process**.                                         | Within a process, a smallest unit of execution is called a **Thread**.                    |
| 2   | A Process has its own memory space and system resources.                                   | Within a process, Threads share process's memory space and system resources.              |
| 3   | Process can communicate with each other which is called IPC (Inter-Process Communication). | Threads can easily communicate to each other because they share a process's memory space. |
| 4   | Generally, crashing of one process can not crash to another processes.                     | Crashing of one thread may affect an entire process.                                      |

3. **What is the difference between multitasking and multithreading?**

	
| #   | multitasking                                                                                                                                              | multithreading                                                                                                                                                      |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Executing several tasks simultaneously where each task is a separate independent program (process), is called multitasking.                               | Executing several tasks simultaneously where each task is a separate independent part of the same program, is called multithreading.                                |
| 2   | **Example-** While typing a Java program in editor, we can listen audio songs from same system and at the same time we can download a file from internet. | **Example:** While using an e-commerce application, one thread can handle order processing, another can process payments, and another can send email notifications. |
| 3   | Multitasking is best suitable at **OS-Level**.                                                                                                            | Multithreading is best suitable at **Programmatic-Level**.                                                                                                          |


4. **What is context switching, and why is it expensive?**

	- Context switching is a mechanism in which the CPU switches its execution from one process to another process or one thread to another thread.
	- Basically, when the CPU switches from one process to another, the operating system saves the current state of the running process, Then it loads the saved state of another process and resumes its execution.
	- Context switching is expensive because whenever the CPU switches from one process or thread to another, it first CPU saves the current execution state and load the next execution state. During this time, the CPU is not performing actual application work.

5. **What is the difference between concurrency and parallelism?**

	The mechanism in which multiple tasks make progress during overlapping periods of time is called **Concurrency**.
	- In concurrency, tasks may execute by sharing a single core CPU through context switching.
	- Concurrency can be achieved by Threads and ExecutorService Framework.

	The mechanism in which multiple tasks are executed simultaneously using multiple CPU cores is called **Parallelism**.
	- Multiple tasks execute at the same instant of time.
	- Parallelism can be achieved using `parallelStream()` or a `ForkJoinPool`.

6. **What are the advantages and disadvantages of multithreading?**

	Advantage:
	- Better CPU Utilization
	- Improved Performance
	- Resource Sharing
	- Faster Context Switching

	Disadvantage:
	- Race Condition
	- Deadlock
	- Synchronization Overhead
	- Difficulty in Debugging

7. **What is the main thread in Java?**

	- When we execute a java application, the JVM creates and starts a thread which is known as main thread. and the main thread is a non-Daemon thread by default.
	- The main thread is responsible for executing the `main()` method which is considered as entry point for a standard Java application.
	- inside the `main()` method, we can create and start any no. of threads.

8. . **What is a daemon thread?

	- The thread which is executing in the background to provide support for non-Daemon threads (user-Threads) are called **Daemon Threads**.  
	- Example - Garbage Collector : JVM uses GC to destroy the unreachable objects and reclaim the memory.
	- The nature of `[main]` thread is non-daemon by default. and for all the remaining threads, the nature is inherited from parent thread to child thread means:
		- if a parent thread is daemon, then the child thread is also daemon.
		- If a parent thread is not daemon, then the child thread is also not daemon.
	- JVM terminates after all non-daemon threads have completed their execution. but it never waits for daemon threads to complete their execution.

9. Difference between Daemon Thread and User Thread in Java.

| #   | Daemon Thread                                                                                                                           | User Thread (Non-Daemon Thread)                                                 |
| --- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1.  | The thread which is executing in the background to provide support for non-Daemon threads (user-Threads) are called **Daemon Threads**. | A User thread is used for performing application task and business logic.       |
| 2   | JVM terminates even if daemon thread has not completed their execution.                                                                 | JVM terminates only after all non-daemon threads have completed their execution |
| 3   | Example: Garbage Collector thread.                                                                                                      | Example: Main thread and worker threads (user threads)                          |


11. Is it possible to change the daemon nature of the `[main]` thread in Java?

	- We know that the nature of  [main] thread is non-daemon by default. 
	- Since the [main] thread is created and started by the JVM before invoking the `main()` method and We cannot change its daemon nature  from within the `main()` method.
	- Because we can only set the daemon nature of a thread only before starting it. 
	- If we try to change its daemon nature after it has started, we will get an `IllegalThreadStateException`

12. How to create a Daemon Thread?

	We can use `setDaemon(true)` method on a thread to make it a Daemon Thread.

13. What happens when all User Threads (non-daemon Thread) finish execution?

	- JVM terminates after all non-daemon threads have completed their execution. but it never waits for daemon threads to complete their execution. 
	- It is possible that a daemon thread has half completed its execution and meanwhile all the worker threads (non-daemon threads) and the main thread have completed their execution. in this scenario, JVM terminates without waiting for the daemon thread to complete.

14. Can we change the daemon nature of a thread after starting it?

	No, we cannot change the daemon nature of a thread after starting it and if we try to do so then JVM will throw `IllegalThreadStateException`.

15. **What is thread priority?**

	- In Java, every thread has a priority, it can be either default priority or a customized priority which is assigned by a programmer.
	- The valid range of thread-priority is **1-10**.
		- 1 is Minimum Priority (`MIN_PRIORITY`)
		- 5 is Normal Priority (`NORM_PRIORITY`)
		- 10 is Maximum Priority(`MAX_PRIORITY`)
	- The Thread Scheduler gives the preference for a thread with a higher priority but it does not guarantee that the thread will execute first.
	- If two threads have the same priority then we cannot predict their exact execution order because it totally depends on the Thread-Scheduler.
	- The default priority of the **main** thread is 5. For other threads, the default priority is inherited from their parent.

16. **Is thread priority reliable across platforms?**

	No, Thread priority is not reliable across platforms because thread scheduling depends on the underlying operating system and JVM implementation. Therefore, we should not rely on thread priority to control the execution order of threads.
## 2. Creating and running threads

11. **How do you create your own thread?**
	We can define a Thread in the following two ways:
	1. By extending `Thread` class
	2. By implementing `Runnable` interface
	![define-a-thread](define-a-thread.drawio.svg)

12. **Explain how to create a thread by extending the Thread class.**

	1. Create a class that extends the `Thread` class.
	2. Override the `run()` method of the `Thread` class.
	3. Inside the **`run()`** method, write the task/code that the thread will execute.
	4. Create an instance of the class that extends the `Thread` class.
	5. Call the `start()` method on the Thread object to start a new thread.

13. **Explain how to create a thread by implementing the Runnable interface.**

	1. Create a class that implements the `Runnable` interface.
	2. override the `run()` method of the `Runnable` interface.
	3. Inside the run() method, write the task/code that the thread will execute.
	4. Create an instance of the class that implemented `Runnable` interface.
	5. Pass the **Runnable** object to the **Thread** class constructor.
	6. Call the start() method on the Thread object to start a new thread.

14. **Which way is better for creating a thread: extending `Thread` class or implementing `Runnable` interface?**
	
	We can create a Thread in two ways:
	1. By extending `Thread` class
	2. By implementing `Runnable` interface

	In the first approach where we create a thread by extending the `Thread` class. 
	
	We know that Java does not support multiple inheritance. therefore, if a class extends the `Thread` class then there is no chance that it will extend any other class as well.
	and as a result, we miss the inheritance benefit.

	In the second approach where we create a thread by implementing the Runnable interface. 
	
	We know that a class implements an interface and at the same time it extends other class as well.

	in this approach, we don't miss the inheritance benefit. 

That's why By implementing `Runnable` interface approach is recommended over extending the `Thread` class.

15. **What is the difference between `Runnable` and `Callable`?**


| #   | `Runnable`                                                             | `Callable`                                                                        |
| --- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 1   | `Runnable` is a functional interface available in `java.lang` package. | `Callable` is a functional interface available in `java.util.concurrent` package. |
| 2   | It contains an abstract method `run()`.                                | It contains an abstract method `call()`.                                          |
| 3   | The `run()` method has a `void` return type.                           | The `call()` method returns a value of type `V`.                                  |
| 4   | It cannot return a result directly.                                    | It can return a result.                                                           |
| 5   | It cannot declare checked exceptions.                                  | It can declare checked exceptions.                                                |
| 6   | It can be executed using the `Thread` class or `ExecutorService`.      | It is generally executed using `ExecutorService`.                                 |


14. **Why don't we call `run()` directly when we want multithreading?**

	We don't call the `run()` method directly because it behaves like a normal method call and executes in the current thread. 

	If we want to achieve multithreading, we should call the `start()` method  which creates a new thread of execution and this thread will call `run()` method internally.

15. **Why can't we call `start()` twice on a thread, and which exception is thrown?**

	We cannot call the `start()` method twice on the same thread because a thread can be started only once during its lifecycle. 

	Once we start a thread, it goes into its Thread lifecycle. and once it terminates, we can not start the same thread again. and if we try to start it again, we will get `IllegalThreadStateException`.
16. **Can you create a thread using a lambda expression? Why does that work?**

	Yes, we can create a thread using a lambda expression because the `Runnable` interface is a functional interface. It contains only one abstract method, which is `run()`.

	Lambda Expression is responsible to give the implementation of that abstract method. and in this way, we don't need to implement the `Runnable` interface explicitly by creating a class.
17. **What is the difference between `start()` and `run()` in terms of the call stack?**

	When we call the `start()` method, JVM creates a new thread with its own separate stack which will be responsible to call `run()` method in its own stack.

	Whereas, when we call `run()` method directly then it behaves like a normal method call and will execute in the current thread stack.
## 3. Thread life cycle and control

17. **Explain the thread life cycle and what causes each state transition.**

	Java has six thread states: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING and TERMINATED.

	NEW ➜ RUNNABLE ➜ BLOCKED ➜ RUNNABLE ➜ ... ➜ TERMINATED
	
	NEW ➜ RUNNABLE ➜ WAITING / TIMED_WAITING ➜ RUNNABLE ➜ ... ➜ TERMINATED

	- Initially, when we create a thread object, it enters into the <mark>NEW</mark> state. When we call the start() method, it moves to the RUNNABLE state, <mark>where</mark> it is ready for execution or currently executing.
	- Whenever multiple threads are trying to execute a synchronized instance method on the same object then JVM decides which thread is allowed for execution. Whichever thread is getting scheduled to execute that synchronized method will acquire that Object Lock, while other threads will be in <mark>BLOCKED</mark> State.
	- in inter-thread communication, when a Thread which is expecting updation is responsible to call wait() method on that required object then, immediately the Thread will enter into <mark>WAITING</mark> state in indefinite time. 
	- When a thread waits for a specified amount of time then it will go into <mark>TIMED_WAITING</mark> state.
	- Finally, when the run() method completes its execution or terminates due to an uncaught exception, the thread enters the <mark>TERMINATED</mark> state.

	![full-thread-lifecycle](./images/full-thread-lifecycle.drawio.svg)
18. **What is the difference between the `BLOCKED`, `WAITING` and `TIMED_WAITING` states?**


| #   | `BLOCKED`                                                                                                                                                                                                                                                                                                        | `WAITING`                                                                                                                                                                                                                                                        | `TIMED_WAITING`                                                                                                                                                                              |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Whenever multiple threads are trying to execute a synchronized instance method on the same object then JVM decides which thread is allowed for execution. Whichever thread is getting scheduled to execute that synchronized method will acquire that Object Lock, while other threads will be in Blocked State. | In inter-thread communication, when a Thread which is expecting updation is responsible to call wait() method on that required object then, immediately the Thread will enter into WAITING state in indefinite time. common methods are: `wait()`, `join()` etc. | When a thread waits for a specified amount of time then it will go into `TIMED_WAITING`. Common Methods are: - `Thread.sleep(milliseconds)`, `wait(milliseconds)`, `join(milliseconds)` etc. |

19. **What does `join()` do? When would you use it?**
	
	The `join()` method in Java is used when one thread wants to wait for another thread to complete its execution.
	
	**Example:** 
	
	Suppose we have two threads
		- Thread A: Generates a report.
		- Thread B: Sends an email containing that report.
		
	Report must be prepare before sending that email then Thread B has to wait for Thread A to complete its execution and we can achieve this by using `join()`.
		
19. **What is the difference between `sleep()` and `wait()`?**

| #   | `sleep()`                                                                                                                                      | `wait()`                                                 |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| 1   | `sleep()` is a static method of `Thread` class                                                                                                 | `wait()` is an instance method of `Object` class.        |
| 2   | `sleep()` method is used to pause the execution of the current thread for a specific time.                                                     | `wait()` method is used for inter-thread communication.  |
| 3   | when `sleep()` method pause the execution of the current thread for a specific time, it does not release the monitor lock held by that thread. | `wait()` method releases the monitor lock of the object. |

20. **What does `yield()` do, and how does it differ from `sleep()`?**

	A yield() method is a static method of Thread class which is used to stop the currently executing thread and will give a chance to other waiting threads of the same priority. If in case there are no waiting threads or if all the waiting threads have low priority then the same thread will continue its execution.
	
21. **How do you stop a thread safely? Why are `stop()` and `suspend()` deprecated?**
22. **How does thread interruption work? What does `interrupt()` do when a thread is sleeping or waiting?**
23. **Why does `Thread.sleep()` require a try-catch block or a `throws` clause?**
24. **What is an uncaught exception handler for a thread? What happens when a thread throws an unhandled exception?**

## 4. Synchronization and locks

26. What is synchronization, and why do we need it?
	- `synchronized` defines as- **One Thread at a time on a particular shared object.**
	- `synchronized` is a keyword which is applicable for methods and blocks only.
	- If a method or block is declared with `synchronized` then - <mark>At a time only one Thread is allow to execute that method or block on a particular shared object</mark>.
	- The main advantage of `synchronized` keyword is- **"It resolves data inconsistency problem"**.
	- The main disadvantage of `synchronized` keyword is- **"It increases waiting time of Threads and creates performance problems."**
	
		Hence, if there is no specific requirement then never recommended to use `synchronized` keyword.
26. What is a race condition, and which situations can cause one?

	At a particular time (may be in nanosecond level), if multiple threads are trying to access or modify the shared object data then there is a chance that calculation of that object data may not be correct.
	This condition is called a **Race Condition**.

	We have an SBI account and the following platforms are there which handles money transfer:
	1. GPay
	2. PhonePe
	3. ATM

	The account holder (name: Alpha) uses UPI platforms (GPay & PhonePe) whereas ATM (which belongs to the same account) is used by his friend (Beta).


	Alpha decides to send an amount of INR 600/- to a shopkeeper.
	At the same time, Beta is withdrawing an amount of INR 700/- from the same account.
	consider, Alpha and Beta are not co-ordinating of money transfer information.

	Alpha's Gpay initiates the money transfer. The Gpay-thread sees total balance = INR 1000/- . since sending amount is INR 600 and (600 < 1000), he can send the money.

	The Gpay-thread takes 10 milliseconds to transfer. At the same time Beta checks through ATM and finds total amount = INR 1000/-. since the withdrawl amount is INR 700 and (700 < 1000), he can withdraw the money.
	It means currently both are eligible to perform the money transfer process on his own.

	Beta's ATM withdrawl also initiates within that same 10-millisecond window.

	both succeed their payment process.
	```text
	Account Balance = 1000
	GPay transfer   = 600
	Remaining       = 1000 - 600 = 400
	ATM withdrawal  = 700
	Remaining       = 400 - 700 = -300
	```

	The bank is now in loss.
	This is called a **Race condition**.

	![race-condition](./images/race-condition.drawio.svg)
27. What is a critical section?
28. What is the difference between a synchronized method and a synchronized block?Which would you prefer and why?
29. What is an object lock (monitor), what is its purpose, and who acquires it?

	- `synchronized` keyword on Instance Method works on **Object-Level Lock**.
	- In java every object gets exactly one object lock.

	If a thread wants to execute a synchronized instance method then…
	- it needs to acquire that object lock.
	- At the same time, if multiple threads are trying to execute a synchronized instance method on the same object, then the JVM decides which thread is allowed for execution (order not guaranteed).
	- Whichever thread is getting scheduled to execute that synchronized method will acquire that Object Lock, while other threads will be in Blocked State.
	- Once the thread finishes execution (normally or via exception), it releases the Object Lock.
>	When a Thread executes any `synchronized` instance method, other Threads are not allowed to execute any `synchronized` instance method on that **same object** simultaneously.
>	
>	But at the same time, other Threads are allowed to execute:
>	-  non-synchronized instance methods of the same object
>	- `synchronized` static methods of that class
>	- non-synchronized static method of that class
>	[Lock concept is implements based on object but not based on method].
30. What is a class-level lock, and why do we need it?

	- `synchronized` keyword on Static Method works on **Class-Level Lock**.
	- In java every class gets **exactly one class lock**.

	If a thread wants to execute a synchronized static method then...
	- it needs to acquire the class lock — that is, the Object Lock held by the Class object itself (`ClassName.class`), not any instance's lock.
	- At the same time if multiple threads are trying to execute a synchronized static method on the same class, then the JVM decides which thread is allowed for execution (order not guaranteed).
	- Whichever thread is getting scheduled to execute that synchronized static method, will acquire that Class lock, while other threads will be in Blocked State.
	- Once the thread finishes execution (normally or via exception), it releases the Class object's lock.
>	[!NOTE]
>	Once a Thread acquires **class lock** to execute static synchronized method, then other Threads are not allowed to execute any other `static synchronized` method of that same class simultaneously.
>	
>	But remaining Threads are allowed to execute:
>	- `synchronized` instance method of an object of that class
>	- non-synchronized instance methods of an object of that class
>	- non-synchronized static methods of that class
31. What is the difference between an object lock and a class lock? Can two threads run a static synchronized method and an instance synchronized method at the same time?
32. What is reentrancy? Is `synchronized` reentrant?
33. If a thread holds a lock and calls another synchronized method on the same object, what happens?
34. Can a constructor be synchronized? Can a variable be synchronized?
35. Is a `synchronized` block on a `String` literal or an `Integer` safe? Why or why not?
36. What is the difference between a synchronized collection and a concurrent collection?

## 5. The Java Memory Model, `volatile` and atomicity

38. What is the Java Memory Model?
39. What does the `volatile` keyword do? What problem does it solve?
40. What is the difference between `volatile` and `synchronized`?
41. Does `volatile` make `count++` thread-safe? Why or why not?
42. What is the happens-before relationship?
43. What are visibility, atomicity and ordering issues in multithreading?
44. What is instruction reordering, and how do `volatile` and `synchronized` prevent problems from it?
45. What is double-checked locking in a Singleton, and why is `volatile` required?
46. What are atomic classes (`AtomicInteger`, `AtomicReference`)? How do they work internally (CAS)?
47. What is Compare-And-Swap, and what is the ABA problem?
48. What is the difference between `AtomicInteger` and a synchronized counter? When would you use each?
49. What is `LongAdder`, and when is it better than `AtomicLong`?

## 6. Inter-thread communication

50. What is inter-thread communication?
51. Why are `wait()`, `notify()` and `notifyAll()` defined in `Object` and not in `Thread`?
52. Why must `wait()` and `notify()` be called from a synchronized context? What happens if they aren't?
53. What is the difference between `notify()` and `notifyAll()`? When can `notify()` cause problems?
54. What are spurious wakeups, and why should `wait()` be called inside a loop?
55. Does `wait()` release the lock? Does `sleep()` release it?
56. How would you implement the producer-consumer problem using `wait()` and `notify()`?
57. How would you implement producer-consumer using a `BlockingQueue`? Which approach do you prefer in production?
58. Where did you use the producer-consumer pattern in your project?

## 7. Deadlock, livelock and starvation

59. What is a deadlock? What are the four conditions required for it?
60. Write a program that creates a deadlock.
61. How do you detect a deadlock in a running application (thread dump, `jstack`, `ThreadMXBean`)?
62. How do you prevent or avoid deadlocks (lock ordering, `tryLock` with timeout)?
63. What is a livelock?
64. What is thread starvation, and what causes it?
65. How do you read a thread dump? What would you look for in a production hang?

## 8. Executor framework and thread pools

66. What is `ExecutorService` in Java, and why is it preferred over creating threads manually?
67. What are the different types of thread pools (`newFixedThreadPool`, `newCachedThreadPool`, `newSingleThreadExecutor`, `newScheduledThreadPool`)?
68. What is the difference between `execute()` and `submit()`?
69. What are the core parameters of `ThreadPoolExecutor` (core size, max size, queue, keep-alive, rejection policy)?
70. In what order does a `ThreadPoolExecutor` create threads and queue tasks?
71. What are the rejection policies, and which one would you choose?
72. What are the problems with `newFixedThreadPool` and `newCachedThreadPool` in production (unbounded queue, unbounded threads)?
73. How do you size a thread pool for CPU-bound and I/O-bound tasks?
74. What is the difference between `shutdown()` and `shutdownNow()`? What is `awaitTermination()`?
75. What is `ScheduledExecutorService`? How does `scheduleAtFixedRate` differ from `scheduleWithFixedDelay`?
76. What is `ForkJoinPool`, and what is work stealing?
77. What happens if a task submitted to an executor throws an exception?

## 9. Future and CompletableFuture

78. What is a `Future`? What are its limitations?
79. What is the difference between `Future.get()` blocking and a timeout version?
80. What is `CompletableFuture`, and how does it improve on `Future`?
81. What is the difference between `thenApply`, `thenCompose` and `thenCombine`?
82. How do you run several service calls in parallel and combine the results (`allOf`, `anyOf`)? Use an example like fetching order, payment and inventory data.
83. How do you handle exceptions in a `CompletableFuture` chain (`exceptionally`, `handle`)?
84. Which thread pool does `CompletableFuture.supplyAsync()` use by default? Why might you pass your own executor?

## 10. Locks API and synchronizers

85. What is the difference between `synchronized` and `ReentrantLock`?
86. What are `tryLock()`, `lockInterruptibly()` and fair locks in `ReentrantLock`?
87. What is a `Condition`, and how does it relate to `wait()`/`notify()`?
88. What is `ReadWriteLock`, and when would it help?
89. What is `StampedLock`, and what is optimistic reading?
90. What is a `CountDownLatch`? Give a use case such as service startup checks.
91. What is the difference between `CountDownLatch` and `CyclicBarrier`?
92. What is a `Semaphore`? How would you use one to limit concurrent access to an external payment gateway?
93. What are `Phaser` and `Exchanger`?

## 11. ThreadLocal and concurrent collections

94. What is `ThreadLocal`, and where is it used (user context, `SimpleDateFormat`, transaction context)?
95. Can `ThreadLocal` cause a memory leak in a thread pool? How do you prevent it?
96. What is the difference between `HashMap`, `Hashtable`, `Collections.synchronizedMap` and `ConcurrentHashMap`?
97. How does `ConcurrentHashMap` achieve thread safety in Java 8?
98. What is `CopyOnWriteArrayList`, and when is it a good choice?
99. What are `BlockingQueue` implementations, and how do they differ (`ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`, `SynchronousQueue`)?
100. What is the difference between `ConcurrentLinkedQueue` and `LinkedBlockingQueue`?

## 12. Modern concurrency

101. What are virtual threads in Java 21, and what problem do they solve?
102. How do virtual threads differ from platform threads? When would they not help?
103. What is structured concurrency?
104. What is the difference between parallel streams and an executor? When can `parallelStream()` hurt performance?

## 13. Scenarios and coding

105. Two threads increment a shared counter 1000 times each, and the result is less than 2000. Why, and how would you fix it?
106. How would you make a Singleton class thread-safe? Compare eager, synchronized method, double-checked locking, and the holder class approach.
107. Write a program to print odd and even numbers using two threads in sequence.
108. Write a program to print numbers 1 to 10 using three threads in round-robin order.
109. Implement a thread-safe bounded buffer or blocking queue.
110. Implement a simple rate limiter, or limit an `OrderService` to N concurrent requests.
111. How would you process 10,000 orders in parallel and wait for all to finish?
112. Your production service slows down under load and CPU is at 100%. How do you investigate thread-related causes?
113. Your application's thread pool is exhausted and requests are timing out. How do you diagnose and fix it?
114. How do you ensure thread safety in a Spring Boot application (singleton beans, shared state, request-scoped data)?
115. Where did you use multithreading, executors or `CompletableFuture` in your project?