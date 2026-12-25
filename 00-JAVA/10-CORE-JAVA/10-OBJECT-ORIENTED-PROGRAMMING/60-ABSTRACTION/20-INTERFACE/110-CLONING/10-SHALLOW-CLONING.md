## Example : Shallow Cloning
`Address.java`
```java
package com.cloning.shallowClone;

public class Address {
	private String area;

	public Address(String area) {
		super();
		this.area = area;
	}

	public String getArea() {
		return area;
	}

	public void setArea(String area) {
		this.area = area;
	}

}
```
`Employee.java`
```java
package com.cloning.shallowClone;

public class Employee implements Cloneable {

	private String employeeName;
	private Address address; // reference variable

	public Employee(String employeeName, Address address) {
		super();
		this.employeeName = employeeName;
		this.address = address;
	}

	public String getEmployeeName() {
		return employeeName;
	}

	public void setEmployeeName(String employeeName) {
		this.employeeName = employeeName;
	}

	public Address getAddress() {
		return address;
	}

	public void setAddress(Address address) {
		this.address = address;
	}
	
	
	/**
	 * The process of creating a copy of an existing object with the 
	 * same state in a new memory location, where primitive variables are 
	 * copied independently but reference variables point to the same object 
	 * as those in the original object, is called Shallow cloning. 
	 */
	
	
	// super.clone() creates a new Employee object with the same state
	// but both the object will refer to the same Address object
	@Override
	public Employee clone() throws CloneNotSupportedException {
		return (Employee)super.clone();
	}

}
```
`Driver.java`
```java
```