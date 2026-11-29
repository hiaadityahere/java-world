# Interface Declaration & Implementation
1. Whenever we are implementing an interface, for each and every method of that interface, we have to provide implementation; otherwise, we have to declare the class as `abstract`, and then the next level child class is responsible for providing the implementation.
2. Every interface method is always `public` and `abstract`, whether we are declaring it or not; hence, whenever we are implementing an interface method, compulsory we should declare it as `public` otherwise we will get compile-time error.
```java
package oops.practiceInterface.interfaceIntroduction;

public interface Interf {
	void m1();
	void m2();
}

abstract class ServiceProvider implements Interf {

	public void m1() {
		
	}
}

class SubServiceProvider extends ServiceProvider {
	public void m2() {
		
	}
}
```