1. What is OOP, and why do we need it?
2. What are the main advantages of OOP?
3. What are the four pillars of OOP in Java?
4. what is the difference between class and object?

	
| #   | Class                                                                                                              | Object                                                                                                                                                                            |
| --- | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | A Class is a **blueprint** / **template** for creating objects. <br>or we can say- Class is definition of objects. | An Object is an instance of a class that represents a real-world entity with **Properties (Variables)** and **Behaviors (Methods)**.                                              |
| 2   | A class can be created by using `class` keyword followed by **ClassName** written in Pascal Case.                  | In general, an Object can be created by using `new` keyword.                                                                                                                      |
| 3   | There is only one way to define a class, i.e., `class Employee {}`                                                 | There are multiple ways to create an object, such as- `new` Keyword, `clone()`, deserialization, Copy Constructor, Using Reflection, Using Factor Methods, Using String literals. |
| 4   | A class can exist without an object.                                                                               | An object can't exist without a class.                                                                                                                                            |
| 5   | A class does not allocate memory when it is created.                                                               | An object allocates memory when it is created.                                                                                                                                    |
| 6   | Class metadata is stored in Metaspace.                                                                             | An object are stored inside heap memeory.                                                                                                                                         |
| 7   | A **ClassLoader** is responsible for load a class into **JVM**.                                                    | A JVM is responsible to allocate memory for objects inside **Heap**.                                                                                                              |


5. Can you give a real-world example of encapsulation?
6. What is the difference between abstraction and encapsulation?
7. What is the difference between method overloading and method overriding?
8. What is the purpose of method overloading?
9. What is dynamic method dispatch?
10. What is an abstract class?
11. What are the advantages and disadvantages of inheritance?
12. What are the is-a and has-a relationships?
13. Why is it advisable to prefer has-a (composition) over is-a (inheritance)?
14. What is the difference between a `final` method and a `private` method?
# Interface
1. What changes were made to interfaces from Java 7 to Java 9?
2. Why were default and static methods added to interfaces?
3. Why were private methods introduced in interfaces in Java 9?
4. Why do we use private methods in general?
5. Is it possible to have a concrete method in an interface?
6. What is the diamond problem in Java, and how does Java handle it?
7. Abstract classes and interfaces seem to do similar work. What is the difference, and when would you use each?

	Abstract Class and Interface both are used to achieve **abstraction** but they use in different scenarios. Let me explain -

	Suppose as a developer i decide that every payment class like `UPI`, `card`, and `netBanking` must have a pay functionality. I have decided **what** has to be done but other developer who is responsible for implementation, he will decide the **how** part. in this scenario i will use `PaymentProcessor` as an interface which provides the contract and the implementing classes `UPI`, `card`, and `netBanking` must have to give the implementation.

	Second Scenario - Some functionality is **common** for all classes like validating the amount which i don't want to write again and again for all classes. so i will implement that part myself and leave the remaining methods as abstract. there i will use an **abstract class**. which contains both abstract as well as concrete methods means it provides **partial implementation**.

	these are design-wise difference between an interface and an abstract class.

	now, the technical differences between an interface and an abstract class are - 
	1. A class can extend only one abstract class but it implements multiple interfaces and in this way Java supports **multiple inheritance**.
	2. An abstract class can have **constructors** and **instance variables** so that it can maintain the state across all the implementing classes but interface cannot have a constructor and its variables are by default public static final whether we write or not.

	Now, from Java 8 onwards, an interface can also contain method with body using default and static method and from Java 9 onwards it can contain private method. means i can say interface can contain abstract methods as well as concrete methods. 
	
	now it will become more confusing that why we need interface if we already has an abstract class because interface also starts containing abstract as well as concrete methods.
	
	The answer is- **Backward compatibility**. by using an interface we can achieve backward compatibility.

	Suppose we are using abstract class which is extended by `UPI`, `card`, and `netBanking` classes. after 2-3 years, a new requirement comes where i need the functionality for refund where i have requirement that `UPI` and `card` will support it, but suppose netBakning will not.

	If I add refund as an **abstract method** in the abstract class, **all three classes must implement it**. `netBanking` doesn't need it, but still it has to give a **blank implementation**, otherwise the code will not compile.

	But in the interface, I can add refund as a **default method**. It works as an **optional** functionality. `UPI` and `card` will **override** it, and `netBanking` can simply ignore it. No change is required there.

	This is **backward compatibility** where when we add a new feature, the classes which need it can implement easily but the classes which don't need it can ignore it.

	The reason for adding private methods inside interface is - when more than one default method needs a common functionality, there we can add the common logic inside the private method so it can be reused and, also it will be hidden from the implementing classes. 

	The reason for adding static methods inside interface is - when we have a **utility method** which is related to the interface and which **does not depend on any object**. we can call it using the interface name.

	So, in conclusion i can say :
	- if we want to define a **contract** and add new features without breaking the implementing classes, we will use an **interface**.
	- If we want to share **common code and state** across all extended classes, we will use an **abstract class**."

8. What is a functional interface? Can you give examples of existing ones?
9. What is the difference between a functional interface and a marker interface?
10. What is a marker interface?
11. A marker interface has no methods. How does it work internally?
12. Can you write a custom marker interface?