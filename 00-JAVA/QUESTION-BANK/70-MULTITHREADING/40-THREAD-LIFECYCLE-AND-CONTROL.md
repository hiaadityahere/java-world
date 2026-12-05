1. What are the different states in the lifecycle of a thread?

	(or)

	Explain the lifecycle of a thread.

	1. NEW
		- initially, when we create a Thread object, it enters into the NEW state.
		- When we call the start() method, it moves to the RUNNABLE state.

	2. RUNNABLE
		- In this state, the thread is either ready for execution or current executing.
		- if it is ready for execution then thread scheduler is responsible to get CPU time.

	3. BLOCKED
		- Whenever multiple threads try to execute a synchronized instance method on the same object, the thread scheduler decides which one thread gets the CPU time. the thread which successfully acquires that object's monitor lock will get the opportunity to execute that synchronized method while the other threads which are still attempting to acquire that same lock, will enter into BLOCKED state.

	4. WAITING
		- During inter-thread communication, when a thread calls the `wait()` method on an object, it enters the WAITING state and releases the object's monitor lock.
		- The thread will remain in the WAITING state till it receives notification through `notify()` / `notifyAll()` or gets interrupted. 

	5. TIMED_WAITING
		- When a thread waits for a specified amount of time, it enters the TIMED_WAITING state.    
		- Examples:
		    1. `Thread.sleep(time)`
		    2. `Object.wait(time)`
		    3. `Thread.join(time)`

	6. TERMINATED
		- when the `run()` method completes its execution or terminates due to an uncaught exception, the thread enters into the `TERMINATED` state.

2. How can we check the current state of a thread?

	We can check the current state of a thread using the `getState()` method.

3. How do you make the main thread wait until another thread completes its execution?

	using the `join()` method.

4. 