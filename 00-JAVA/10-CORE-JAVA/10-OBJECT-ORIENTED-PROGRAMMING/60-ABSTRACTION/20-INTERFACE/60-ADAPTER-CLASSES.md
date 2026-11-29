# Adapter Classes
Adapter class is simple java class that implements an interface with only empty implementation.
```java
interface X {
	
	m1();
	m2();
	m3();
	...
	...
	m1000();
}
```

```java
abstract class Adapterx implements X {
	m1() {}
	m2() {}
	m3() {}
	...
	...
	m1000() {}
}
```
If we implement an interface, for each and every method of that interface compulsory we should provide implementation whether it is required or not required.
```java
class Test implements X {
	m3() {
		// giving implementation
		// 10 lines
	}
	
	m1() {}
	m2() {}
	...
	...
	m1000() {}
}
```
The problem in this approach is- it increases length of the code and reduces readability.
We can solve this problem by using **`Adapter Classes`**.
Instead of implementing interface if we extend adapter class, we have to provide implementation only for required methods and we are not responsible to provide implementation for each and every method of the interface so that length of the code will be reduced.
```java
class Test extends AdapterX {
	
	m3() {
		// giving implementation
		// 10 lines
	}
}

class Sample extends AdapterX {

	m7 () {
		// giving implementation
		// 10 lines
	}
}

class Demo implements AdapterX {
	
	m1000() {
		// giving implementation
		// 10 lines
	}
}
```
![adapterClass-introduction](./images/adapterClass-introduction.drawio.svg)

we can develop a servlet in the following three ways:
1. By implementing `Servlet` (I)
2. By extending `GenericServlet` (AC)
3. By extending `HttpServlet` (AC)
![servlet-interface](./images/servlet-interface.drawio.svg)
If we implement `Servlet` interface, for each and every methods of that interface we should provide implementation. it increases length of the code and reduces readability.

Instead of implementing `Servlet` interface directly if we extend `Generic` Interface, we have to provide implementation only for **`service()`** method and for all remaining methods we are not required to provide implementation. 

Hence more or less `GenericServlet` access adapter class for `Servlet` interface.

>[!NOTE]
>**Market Interface** and **Adapter Classes** simplifies complexity of programming and these are best utilities to programmers and programmer's life will become simple.