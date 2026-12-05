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