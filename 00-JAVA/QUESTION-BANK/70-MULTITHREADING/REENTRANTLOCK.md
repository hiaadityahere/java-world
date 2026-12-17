1. **What is `ReentrantLock`? Why is it called Reentrant?**

	- `ReentrantLock` is an implementation of the `Lock` interface.
	- The term _reentrant_ means that the same thread can acquire the same lock multiple times without getting blocked.
	- Internally, `ReentrantLock` maintains a record of how many times the current thread has acquired the lock. Every successful `lock()` method increments the hold count by one and every `unlock()` method decrements it by one. and When the hold count becomes zero, it means that the lock has been completely released.

2. **What is the difference between synchronized and ReentrantLock?**

	1. No control over lock acquisition

		We know that - Whenever multiple threads try to execute a synchronized instance method on the same object, the thread scheduler decides which one thread gets the CPU time. the thread which successfully acquires that object's monitor lock will get the opportunity to execute that synchronized method while the other threads which are still attempting to acquire that same lock, will enter into BLOCKED state.

		But what if, instead of making these threads wait for the lock, we want to give them an opportunity to perform some other work until they acquire the lock?

		We don't get this flexibility with a synchronized block or synchronized method.

		in fact, with synchronized, we have no such methods to know that the monitor lock is available or not.

		But in `Lock` interface provides a method `tryLock()` which gives us this flexibility.

	2. No timeout
		
		When we use a synchronized block, there is no way to tell how long a thread should wait to acquire the monitor lock.

		means

		what if we want a thread to wait for only 2 seconds to acquire a lock? If it cannot acquire the lock within that time, it should perform some alternative operation.

		But, the `Lock` interface provides `tryLock(long time, TimeUnit unit)` method.

	3. No fairness
		 - The mechanism of acquiring a lock in the same order in which threads have been waiting for it, mainly known as **First-In, First-Out (FIFO)**, it is called **Fairness**.
		- This mechanism ensures that the thread which has been waiting for the longest time will get the first opportunity to acquire the lock when the lock will become available. 
		- In this way, it reduces the possibility of thread starvation.
			
		we can't achieve this by using synchronized keyword. and as a result sometimes a thread may experience starvation.

		But, under `Lock` interface and inside `ReentrantLock` provides an option to enable a fairness policy.
3. **How can we enable Fairness policy?**

	We can enable the Fairness policy by passing `true` to the `ReentrantLock` constructor. `ReentrantLock lock = new ReentrantLock(true);`

4. **What happens if we call `unlock()` method more number of time than `lock()` ?**

	or

	**What happens if call `unlock()` method without `lock()`?**

	we will get `llegalMonitorStateException`.

5. **Why we should use try-finally  with `lock()` and `unlock()`?**

	Suppose a thread acquires the lock and starts working on the critical section. while working, it encounters an exception. at the moment, it gets the exception which is not handled, the thread will be terminated and the `unlock()` method which is placed after the critical section will never execute.

	Since this thread has terminated without releasing the lock, the other threads which were in the BLOCKED state will keep waiting and never get the chance to acquire that monitor lock.

	To avoid this situation, we should use **try-with-finally** which ensures that no matter whether the currently executing thread encounter an exception or not, it will release the lock and allow other threads to acquire it.

6. **What happens if we forget to call `unlock()`?**

	If we forget to call `unlock()`, means the lock is never released and as a result every other threads block forever.

7. What are some of the important methods of `ReentrantLock` ?
	- `lock()`
	- `unlock()`
	- `tryLock()`
	- `tryLock(long timeout, TimeUnit unit)`
	- `lockInterruptibly()`
	- `isLocked()`
	- `isHeldByCurrentThread()`
	- `isFair()`
	
	1. `lock()`
	
		 `lock()` is used to acquire a lock before executing a critical section. it acquires the lock on a thread, if the lock is available.
	
	2. `unlock()`
	
		`unlock()` is used when we want to exit after working on critical section. it releases the lock held by the current thread and when the hold count becomes zero then other waiting threads can acquire the lock.
	
	3. `tryLock()`
	
		We know that - Whenever multiple threads try to execute a synchronized instance method on the same object, the thread scheduler decides which one thread gets the CPU time. the thread which successfully acquires that object's monitor lock will get the opportunity to execute that synchronized method while the other threads which are still attempting to acquire that same lock, will enter into BLOCKED state.
	
		So instead of living in BLOCKED state and doing nothing, the `tryLock()` method says if the lock is available then acquires it and do the assigned work and if the thread successfully acquires the lock then `tryLock()` method returns `true` otherwise `false`.
	
	4. `tryLock(long timeout, TimeUnit unit)`
	
		`tryLock(long timeout, TimeUnit unit)` is an overloaded method of `tryLock()` which waits for the lock for a given time period. if the thread successfully acquires the lock within the given time period then this method returns `true` otherwise `false`.
	
	5. `lockInterruptibly()`
	
		`lockInterruptibly()` is used when a thread wants to acquire a lock. If the lock is already acquired by another thread, it waits for the lock. However, if someone interrupts the waiting thread, it stops waiting and throws `InterruptedException`.
	
	6. `isLocked()`
	
		`isLocked()` method checks whether the lock is currently available or not. if the lock is available then it returns `true` otherwise `false`.
	
	7. `isHeldByCurrentThread()`
	
		`isHeldByCurrentThread()` method checks whether the lock is hold by the current thread or not. if it is held by the current thread then it returns `true` otherwise `false`.
	
	8. `isFair()`
	
		`isFair()` method checks whether fairness policy is enabled on the current `ReentrantLock` instance or not. if it is enabled then this method returns `true` otherwise `false`.
	
