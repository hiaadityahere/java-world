# Cloning
- Cloning is the process of creating a copy of an existing object with the same state in a new memory location.
- Cloning is supported by using `clone()` method of Object class and by default it performs a shallow copy of an object.
- If we want to clone of an object using `clone()` method then owner of the class of that object must implement the `Cloneable`. Otherwise, we will get `CloneNotSupportedException`.
## Types of Cloning
1. Shallow Cloning
2. Deep Cloning
## Shallow Cloning
The process of creating a copy of an existing object with the same state in a new memory location, where primitive variables are copied independently but reference variables point to the same object as those in the original object, is called Shallow cloning.
## Deep Cloning
The process of creating a copy of an existing object with the same state in a new memory location, where primitives variables are copied independently and reference variables point to newly created copies of the original referenced objects, is called Deep Cloning.

1. What is `CloneNotSupportedException` ?

	If we want to clone of an object using `clone()` method then owner of the class of that object must give the permission to clone by implementing the `Cloneable` marker interface. Otherwise, we will get `CloneNotSupportedException`.