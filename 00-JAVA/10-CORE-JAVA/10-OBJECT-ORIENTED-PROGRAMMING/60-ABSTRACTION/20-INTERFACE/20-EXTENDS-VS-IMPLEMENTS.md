# Extends vs Implements
1. A class can extend only one class at a time.
2. An interface can extend any no. of interfaces simultaneously.
	```java
	interface A {
	
	}
	
	interface B {
	
	}
	
	interface C extends A, B {
	
	}
	```
3. A class can implement any no. of interfaces simultaneously.
4. A class can extend another class and can implement any no. of interfaces simultaneously.
	```java
	class A extends B implements C, D, E {
	
	}
	```

Which of the following is valid?
1. A class can extend any no. of classes at a time.
2. A class can implement only one interface at a time.
3. An interface can extend only one interface at a time.
4. An interface can implement any no. of interfaces simultaneously.
5. A class can extend another class or can implement an interface but not both simultaneously.
6. None of the above

**Answer** → 6

---
Consider the following expression **X extends Y**
for which of the following possibilities of X and Y the above expression is valid.
1. Both X and Y should be classes.
2. Both X and Y should be interfaces.
3. Both X and Y can be either classes (or) interfaces.
4. No Restrictions.

**Answer** → 3

---
X extends Y, Z
→ X, Y, Z should be interfaces.

---
X implements Y, Z
→ X should be class.
→ Y, Z should be interfaces.

---
X extends Y implements Z
→ X, Y should be classes.
→ Z should be interface.

---
X implements Y extends Z
→ Compile-Time Error; because we have to take **extends** first followed by **implements**.