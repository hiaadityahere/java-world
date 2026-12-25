## Example : Deep Cloning
`Address.java`
```java
package com.cloning.deepClone;

public class Address implements Cloneable {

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

	@Override
	public Address clone() throws CloneNotSupportedException {
		return (Address)super.clone();
	}
}
```
`Employee.java`
```java
package com.cloning.deepClone;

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
	 * The process of creating a copy of an existing object with 
	 * the same state in a new memory location, 
	 * where primitives variables are copied independently and 
	 * reference variables point to newly created copies of the 
	 * original referenced objects, is called Deep Cloning.
	 */
	
	@Override
	public Employee clone() throws CloneNotSupportedException {
		
		// first, create a copy of the employee object
		Employee employee = (Employee)super.clone();
		
		// then, create a copy of the Address object and assign it to the cloned Employee
		employee.address = this.address.clone();
		
		return employee;
	}
}

```
`Driver.java`
```java
package com.cloning.deepClone;

public class Driver {

	public static void main(String[] args) throws CloneNotSupportedException {
		
		// create the Address object
		Address address = new Address("HSR Layout");
		
		// create the original object
		Employee employee1 = new Employee("Alpha", address);
		
		// create a deep clone of the original object
		Employee employee2 = employee1.clone();
		
		// change the area using the cloned object
		employee2.getAddress().setArea("Whitefield");
		
		// false, because both Employee objects are in different memory locations
		System.out.println(employee1 == employee2); // false
		
		// false, because both have their own Address object
		System.out.println(employee1.getAddress() == employee2.getAddress()); // false
		
		// HSR Layout, the original object is not affected
		System.out.println(employee1.getAddress().getArea());
	}
}
```