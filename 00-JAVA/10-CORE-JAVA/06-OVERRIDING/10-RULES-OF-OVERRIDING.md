## #1
In Overriding, Child class overriding method name and argument types must be same as Parent class overridden method (means method signature must be same). 

![method-signature](./images/method-signature.drawio.svg)

## #2
The return types of the Child class overriding method must be same (or) **covariant** as return types of the Parent class overridden method.
	- Covariant return type concept applicable only for object types but not for primitive types.

Same Type Example
![method-signature](./images/method-signature.drawio.svg)

Covariant Example
![covariant-return-types](./images/covariant-return-types.drawio.svg)

![covariant-return-types-cases](./images/covariant-return-types-cases.drawio.svg)
## #3
Parent class private method is not available to child class and therefore overriding concept is not applicable for private methods.
	- Based on our requirement, we can define exactly same private method in Child class. it is valid and does not comes under overriding concept. 

![private-methods-not-overridden](./images/private-methods-not-overridden.drawio.svg)

## #4
Parent class final method cannot be overridden in the Child Class.
	- Even, we can't write the same method signature inside Child class otherwise we will get Compilation-error.

![final-method-cannot-override](./images/final-method-cannot-override.drawio.svg)

## #5
Parent class abstract method should be overridden to provide implementation inside Child class.

![overridden-abstract-method](./images/overridden-abstract-method.png)

## #6
Parent class non-abstract method can be overridden inside Child-class as abstract method.
	- The main advantage of this approach is- We can stop the availability of Parent method implementation to the next level child classes.

![non-abstract-to-abstract](./images/non-abstract-to-abstract.png)

![overriding-abstract-and-non-abstract](./images/overriding-abstract-and-non-abstract.drawio.svg)

## #7
In overriding, the following modifiers won't keep any restriction:
	1. `synchronized`
	2. `native`
	3. `strictfp`

![modifiers-no-restriction](./images/modifiers-no-restriction.drawio.svg)

![modifier-no-restriction](./images/modifier-no-restriction.png)

![reverse-modifier-no-restriction](./images/reverse-modifier-no-restriction.png)
## #8
while overriding we can't reduce scope of access modifier but we can increase the scope.

![access-modifier](./images/access-modifier.png)

![access-modifier-different-cases](./images/access-modifier-different-cases.drawio.svg)

## #9
If a **Parent class** method throws any **Checked Exception**, then the overriding **Child class** method must throw:
    - The **same exception**, _or_
    - Its **subclasses**, _or_
    - **No exception** at all
	
	There are **no restrictions** for **Unchecked Exceptions**.
![overriding-rules-for-exceptions](./images/overriding-rules-for-exceptions.drawio.svg)

# Method Overriding with respect to static Method
## #10
We can't override a static method as non-static otherwise we will get compile-time error.
![static-to-non-static-error](./images/static-to-non-static-error.png)

## #11
We can't override a non-static method as static otherwise we will get compile-time error.
![non-static-to-static-error](./images/non-static-to-static-error.png)

## #12
If both parent and child class methods are static then we won't get any compile-time error. it seems overriding concept applicable for static methods but it is not overriding and it is method hiding.
![method-hiding-example](./images/method-hiding-example.drawio.svg)

