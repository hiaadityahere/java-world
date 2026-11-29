# Dependency 
Dependency means one class object is depending on another class object.

**Example-1** : An `Employee` class object depends on `Address` class object.

**Example-2**: A `Customer` class object depends on `BankAccount` class object.

**Example-3**: An `EmployeeDetails` class object depends on `PersonalDetails` class object + `EducationalDetails` class object + `Address` class Object + `LastEmployeeDetails` class Object.
# Dependency Injection
The process of injecting **dependency object** into **dependent object** is called **Dependency Injection** (DI).

## Types of Dependency Injection
We can achieve Dependency Injection using three types- 
1. Constructor Injection
2. Setter Injection
3. Field Injection
## 1. Constructor DI
The scenario where dependency is mandatory and immutable, at that time we will be using Constructor DI.

**Advantages:** 
	1. Creates Immutable objects 
	2. Unit testing is easier.
## 2. Setter DI
The scenario where dependency is optional and mutable, at that time we will be using Setter DI.

**Advantages:** 
1. Creates Mutable objects means dependency can be changed after object creation.

**Disadvantages:**
1. If the setter method is not called, then the object can remain in an incomplete state. and even Spring will not throw any error or exception.
## 3. Field DI
The scenario where dependency is optional and mutable, and we want Spring to inject the dependency directly into the instance variable, at that time we will be using Field DI.

**Advantages:**
1. Less boilerplate code (no need to write a constructor or setter method).
2. Easy to implement.

**Disadvantages:**
1. Unit testing is difficult.
2. Cannot create immutable objects using Field DI.
> [!NOTE]
> In **Field DI**, Spring internally uses **Java Reflection API** .
> 
> Reflection API provides the ability to access and modify the private data members of a class at runtime, which allows Spring to inject dependency objects into dependent objects.

