1. **What is thread priority?**

	- In Java, every thread has a priority, it can be either default priority or a customized priority which is assigned by a programmer.
	- The valid range of thread-priority is **1-10**.
		- 1 is Minimum Priority (`MIN_PRIORITY`)
		- 5 is Normal Priority (`NORM_PRIORITY`)
		- 10 is Maximum Priority(`MAX_PRIORITY`)
	- The Thread Scheduler gives the preference for a thread with a higher priority but it does not guarantee that the thread will execute first.
	- If two threads have the same priority then we cannot predict their exact execution order because it totally depends on the Thread-Scheduler.
	- The default priority of the **main** thread is 5. For other threads, the default priority is inherited from their parent.

2. **Is thread priority reliable across platforms?**

	No, Thread priority is not reliable across platforms because thread scheduling depends on the underlying operating system and JVM implementation. Therefore, we should not rely on thread priority to control the execution order of threads.
