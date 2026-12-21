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

3. What is Callable?