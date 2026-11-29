# Interface Variables
- An interface can contain variables.
	The main purpose of interface variable is **to define requirement level constants**.
- Every interface variable is always `public`, `static` and `final` whether we are declaring it or not.
	![interface-variables](./images/interface-variables.drawio.svg)
- Hence within an interface the following variable declarations are equal:
	![8-way-of-writing-interface-variables](./images/8-way-of-writing-interface-variables.drawio.svg)
	1. `int x = 10;`
	2. `public int x = 10;`
	3. `static int x = 10;`
	4. `final int x = 10;`
	5. `public static int x = 10;`
	6. `public final int x = 10;`
	7. `static final int x = 10;`
	8. `public static final int x = 10;`
- As every interface variable is always `public`, `static` and `final`, we can't declare with the following modifiers:
	![variables-restrictions](./images/variables-restrictions.drawio.svg)
- For interface variables compulsory we should perform initialization at the time declaration otheriwse we will get compile-time error.
	Example:
	```java
	interface Interf {
		int x; // compile-time error: = expected
	}
	```
---
Inside interface which of the following variable declarations are allowed?
1. `int x;`
2. `private int x = 10;`
3. `protected int x = 10;`
4. `volatile int x = 10;`
5. `transient int x = 10;`
6. `public static int x = 10;`

Answer → 6

---
- Inside implementation class we can access interface variables but we can't modify values.
	![interface-variables-accessibility](./images/interface-variables-restrictions.drawio.svg)
	