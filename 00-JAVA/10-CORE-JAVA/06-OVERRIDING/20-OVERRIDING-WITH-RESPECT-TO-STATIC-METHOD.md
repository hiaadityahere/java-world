## Method Overriding with respect to static Method
1. We can't override a static method as non-static otherwise we will get compile-time error.
2. We can't override a non-static method as static otherwise we will get compile-time error.
3. If both parent and child class methods are static then we won't get any compile-time error. it seems overriding concept applicable for static methods but it is not overriding and it is method hiding.
## Method Hiding
![method-hiding-example-output](./images/method-hiding-example-output.drawio.svg)

| #   | Method Hiding                                                                           | Method Overriding                                                                           |
| --- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| 1   | Both Parent class overridden method and Child class overriding method should be static. | Both Parent class overridden method and Child class overriding method should be non-static. |
| 2   | Compiler is responsible for method resolution based on reference type.                  | JVM is always responsible for method resolution based on runtime object.                    |
| 3   | it is also known as Compile-time polymorphism, static polymorphism and early binding.   | It is also known as Runtime-polymorphism or Dynamic Polymorphism or late-binding.           |
