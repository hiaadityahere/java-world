1. **What is `ReentrantLock`? Why is it called Reentrant?**

	- `ReentrantLock` is an implementation of the `Lock` interface.
	- The term _reentrant_ means that the same thread can acquire the same lock multiple times without getting blocked.
	- Internally, `ReentrantLock` maintains a record of how many times the current thread has acquired the lock. Every successful `lock()` method increments the hold count by one and every `unlock()` method decrements it by one. and When the hold count becomes zero, it means that the lock has been completely released.

2. **What is the difference between synchronized and ReentrantLock?**

	1. No Control over lock acquisition
	2. No timeout
	3. No fairness
---
	1. No Control Over Lock Acquisition

	We know that - Whenever multiple threads try to execute a synchronized instance method on the same object, the thread scheduler decides which one thread gets the CPU time. the thread which successfully acquires that object's monitor lock will get the opportunity to execute that synchronized method while the other threads which are still attempting to acquire that same lock, will enter into BLOCKED state.

But what if, instead of making these threads wait for the lock, we want to give them an opportunity to perform some other work until they acquire the lock?

We don't get this flexibility with a synchronized block or synchronized method.

in fact, with synchronized, we have no such methods to know that the monitor lock is available or not.

But in `Lock` interface provides a method `tryLock()` which gives us this flexibility.

	2. 

4. 