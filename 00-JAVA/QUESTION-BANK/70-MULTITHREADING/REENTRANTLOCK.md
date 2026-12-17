1. **What is `ReentrantLock`? Why is it called Reentrant?**

	- `ReentrantLock` is an implementation of the `Lock` interface.
	- The term _reentrant_ means that the same thread can acquire the same lock multiple times without getting blocked.
	- Internally, `ReentrantLock` maintains a record of how many times the current thread has acquired the lock. Every successful `lock()` method increments the hold count by one and every `unlock()` method decrements it by one. and When the hold count becomes zero, it means that the lock has been completely released.

2. **What is the difference between synchronized and ReentrantLock?**

	1. No Control over lock acquisition
	2. No timeout
	3. No fairness

	4. 

4. 