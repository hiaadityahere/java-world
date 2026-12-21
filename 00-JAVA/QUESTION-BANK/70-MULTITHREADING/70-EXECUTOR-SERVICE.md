1. **What is the Executor Framework in Java? Why do we use it instead of creating threads manually?**

	An Executor Framework is a framework which helps in managing the creation, execution and lifecycle of threads using thread pools, so that developers don't have to create and manage threads manually and can execute tasks **asynchronously**.

	**Example:** Instead of creating a new thread every time to execute a task, we can submit that task to the Executor Framework, which manages a pool of reusable threads and assigns an available thread to execute the task.

	Instead of creating threads manually, we prefer Executor Framework because of the following reasons:
	1. **Threads consume resources**
	
		We know every thread requires memory for its stack and other resources and creating many threads can increase memory consumption and unnecessary pressure on system resources.

	2. **Thread creation overhead cost**
	
		If we create a new thread for every task then this creation overhead can affect the application performance and especially when the tasks are arriving frequently.

	3. **Context-switching overhead**
	
		- Context switching is a mechanism in which the CPU switches its execution from one process to another process or one thread to another thread.
		- Basically, when the CPU switches from one process to another, the operating system saves the current state of the running process, Then it loads the saved state of another process and resumes its execution.
		- Context switching is expensive because whenever the CPU switches from one process or thread to another, first CPU saves the current execution state and load the next execution state. During this time, the CPU is not performing actual application work.

	4. **No thread reuse**
	
		If we create a new thread manually for every tasks then, we generally create a new thread for every task and it will automatically terminate after the task completion. there is no such mechanism that we can use the same thread again and again.

	5. **Difficult lifecycle management**
	
		When we create a thread manually then it is developer's responsibility to manage their lifecycle such as:
		- Starting threads
		- Handling interruptions
		- coordinating execution
		- proper termination


2. Executor Hierarchy

	![executor-hierarchy](./images/executor-hierarchy.drawio.svg)

3. **What is Callable?**

	- `Callable` is an interface which represents a task that can be executed asynchronously and returns a result and can throw checked exceptions. 
	- It has single abstract method, that is `call()` and it works with `Future`.

4. **What is Future?**

	- A `Future` is an object which is used represent the result of an asynchronous task which may not be available immediately but it will be available in the future once the task completes.
	- A `Future` object is used with, like - `ExecutorService.submit(Callable)` and it allows the developers to:
		1. check whether the task is completed or not by using `isDone()` method.
		2. cancel the task using `cancel()`;
		3. get the result when it is ready by using `get()` method. when we use the `get()` method, the calling thread will enter into WAITING state till the task completes and result is available. 
	
			Example: in the main thread calls `future.get()` method, then the main thread will not proceed ahead will be in BLOCKED state till the other thread which is doing task brings the result.
		4. get exceptions using `get()` method.

5. How a Thread Pool works internally