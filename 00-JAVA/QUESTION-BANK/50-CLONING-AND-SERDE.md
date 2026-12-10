1. What is the difference between deep cloning and shallow cloning?
2. Why do we need cloning?
3. What is `serialVersionUID`, and where did you use it in your project?
4. Is it mandatory to declare a fixed value for `serialVersionUID`? What happens if you don’t?
5. **What is Serialization?**

	Serialization is a process of converting the state of an object into byte stream which can be saved into a file or stored in a DB or transmit over a network.

6. **What is Deserialization?**

	DeSerialization is a process of converting byte stream into a Java object. It is the a reverse process of Serialization.

7. **What is `serialVersionUID`?**

	`serialVersionUID` is a unique version number of a Serializable class, When we deserialize an object, JVM compares the `serialVersionUID` of serialized object with the current class, if both matches means deserialization successful,
	if doesn't match means deserialization fail.

8. **Why do we need `serialVersionUID`?**

	Suppose I have serialized an `Account` object. Later, somebody modifies the `Account` class. Now I am trying to deserialize the old serialized object using the modified class. So JVM needs some way to check whether the serialized object and current class are compatible or not. 
	
	That's where `serialVersionUID` is used.

9. **What happens if `serialVersionUID` does not match?**

	If the `serialVersionUID` of the serialized object and the current class are not matching, **deserialization fails** and we get an `InvalidClassException`.

10. **If deserialization fails because `serialVersionUID` doesn't match, what is the solution?**

	deserialization fails because `serialVersionUID` doesn't match, this situation only occurs when developer does not write `serialVersionUID` explicitly in Serializable class before serialization.
	
	The solution is- Before serialization developer must **write** `serialVersionUID` in the Serializable class.
	
	Now JVM doesn't create it implicitly.
	
	If somebody modifies the fields of that class, instead of getting `InvalidClassException` JVM provides default values for that newly added fields.

11. **What is transient?**

	In Java, **`transient`** is a keyword which is used to ignore an attribute (Instance variable) from being serializing an object.

12. **What happens to the `transient` field after deserialization?**

	Since `transient` keyword is used to ignore an attribute (Instance variable) from being serializing an object therefore during deserialization `transient` fields get their default value.

13. **Can we use `transient` with a method?**

	No. `transient` is used with an attribute (Instance variable).

14. **Can we use `transient` with a `static` variable?**

	`transient` works only for object variables or we can say **Instance Variables**. Since static belongs to class and if we use static for a variable so it is not serialized along with the object.
	
	Therefore, there is no need to use `transient` with a static variable.

15. **What happens if the class has a constructor during serialization, but we remove that constructor before deserialization? Will deserialization fail?**

	constructor is not require during deserialization even if serialized class had the constructor.
	Therefore, if the object was serialized successfully and later we remove the constructor of that class, deserialization can still work.
	
	**Why?**
	Because during deserialization, Java **does not call the constructor of the Serializable class to recreate the object**. The object's serialized state is restored from the serialized data.

16. 