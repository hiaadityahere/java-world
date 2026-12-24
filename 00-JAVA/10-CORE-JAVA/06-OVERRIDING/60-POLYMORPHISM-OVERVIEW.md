# Polymorphism
One name but multiple forms is a concept of **Polymorphism**.
Example-1: Method name is the same but we can apply for different numbers, types, and orders of arguments is called as **Method Overloading**.
![[Pasted image 20261115094724.png]]

Example-2: Method signature is same but in Parent class one type of implementation and in Child class another type of implementation is called as **Method Overriding**.
![[Pasted image 20261115094840.png]]
Example-3: Usage of Parent reference to hold child object is a concept of Polymorphism.
![[Pasted image 20261115095040.png]]
Parent class reference can be used to hold child object but by using that reference we can call only the methods available in Parent class and we can't called Child specific methods.

![[Pasted image 20261115095446.png]]
By using Child reference, we can call both Parent and Child class methods. 

![[Pasted image 20261115095552.png]]

# When we should go for Parent reference to hold Child object.
If we don't know exact runtime type of object then we should go for Parent reference.
Example: The element present in the ArrayList can be any type, it may be Student Object or Customer Object or String Object or StringBuffer object then the return type of `get()`method is Object which can hold any object.
Example: Object o = list.get(0);
![[Pasted image 20261115100406.png]]

![[Pasted image 20261115100514.png]]