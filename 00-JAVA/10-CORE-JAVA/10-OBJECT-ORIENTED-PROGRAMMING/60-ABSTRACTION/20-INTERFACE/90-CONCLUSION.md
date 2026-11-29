Question ➞ Anyway we can't create objects for Abstract Class but abstract class **can contain Constructor**, what is the need?

Answer ➞ Abstract Class constructor will be executed whenever we are creating child-class object to perform initialization of child-class object.
## Approach-1 : Without Having Constructor inside Abstract Class
![abstract-class-with-no-constructor](./images/abstract-class-with-no-constructor.drawio.svg)
## Approach-1 : With Constructor inside Abstract Class
![abstract-class-with-constructor](./images/abstract-class-with-constructor.drawio.svg)
>[!NOTE]
>1. Either directly or indirectly we can't create object for abstract class.

Question ➞ 
Anyway we can't create objects for abstract class and interface but abstract class can contain constructor but interface doesn't contain constructor. What is the reason?

Answer ➞
The main purpose of Constructor is to perform initialization of instance variables.
Abstract class can contain instance variables which are required for child object. to perform initialization of those instance variables, constructor is required for abstract class.

But every variable present inside interface is always **`public`**, **`static`** & **`final`** whether we are declaring or not and there is no chance of existing instance variable inside interface hence constructor concept is not required for interface.

Whenever we are creating child-class object, parent object won't be created, just parent class constructor will be executed for the child object purpose only.

![Parent-class](./images/Parent-class.png)
---
Question ➞ Inside interface every method is always abstract and we can take only abstract methods in abstract also then what is the difference between interface and abstract class i.e. Is it possible to replace interface with abstract class? 

Answer ➞
We can replace interface with abstract class but it is not a good programming practice. this is something like - Recruiting IAS officer for sweeping activity.
If everything is abstract then it is highly recommended to go for an interface but not for abstract class.
![abstract-class-and-interface](./images/abstract-class-and-interface.drawio.svg)


| #   | Abstract Class<br>![abstract-class-x](./images/abstract-class-x.drawio.svg)                                                | Interface<br>![interface-x](./images/interface-x.drawio.svg)                                                 |
| --- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 1   | While extending abstract class, it is not possible to extend any other class and hence we are missing inheritance benefit. | While implementing interface we can extend some other class and hence we won't miss any inheritance benefit. |
| 2   | In this case, object creation is costly. Example- <br>`Test t = new Test();`<br>2min                                       | In this case, Object creation is not costly.<br>Example- `Test t = new Test();`<br>2sec                      |
**Question** ➔ Which of the following are valid?

| Serial No. | Statement                                                                                                                                   | Right/Wrong |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 1          | The Purpose of Constructor is to Create an Object.                                                                                          | ✗           |
| 2          | The Purpose of Constructor is to Initialize an Object but Not to Create Object.                                                             | ✓           |
| 3          | Once Constructor completes then Only Object Creation completes.                                                                             | ✗           |
| 4          | First Object will be Created and then Constructor will be executed.                                                                         | ✓           |
| 5          | The Purpose of **`new`** keyword is to Create Object and the Purpose of Constructor is to Initialize that Object.                           | ✓           |
| 6          | We can’t Create Object for Abstract Class Directly but Indirectly we can Create.                                                            | ✗           |
| 7          | Whenever we are creating Child Class Object Automatically Parent Class Object will be created Internally.                                   | ✗           |
| 8          | Whenever we are creating Child Class Object Automatically Abstract Class Constructor will be executed.                                      | ✓           |
| 9          | Whenever we are creating Child Class Object Automatically Parent Object will be Created.                                                    | ✗           |
| 10         | Whenever we are creating Child Class Object Automatically Parent Constructor will be executed but Parent Object won’t be Created.           | ✓           |
| 11         | Either Directly OR Indirectly we can’t Create Object for Abstract Class and Hence Constructor Concept is Not Applicable for Abstract Class. | ✗           |
| 12         | Interface can contain Constructor.                                                                                                          | ✗           |