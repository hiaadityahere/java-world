# Interface Naming Conflicts
## 1. Method Naming Conflicts
1. **Case-1:**
	If two interfaces contain a method with same signature and same return type then in the implementation class we have to provide implementation for only one method.
	![test-implements-left-and-right|700](./images/test-implements-left-and-right.drawio.svg)
2. **Case-2:**
	If two interfaces contain a method with same name but different argument types then in the implementation class we have to provide implementation for both method and these methods are considered as overloaded methods.
	![overloaded-methods](./images/overloaded-methods.drawio.svg)
3. **Case-3:**
	If two interfaces contain a method with the same signature but different return types then it is impossible to implement both interfaces simultaneously (if return types are not co-variant).
	![not-allowed-and-allowed](./images/not-allowed-and-allowed.drawio.svg)
---
Is a java class can implement any number of interfaces simultaneously ?
**Answer** → **YES** except a particular case: if two interfaces contains a method with the same signature but different return types then it is impossible to implement both interfaces simultaneously.

---
## 2. Variable Naming Conflicts
Two interfaces can contain a variable with the same and there may be a chance of variable naming conflicts but we can solve this problem by using interface names.
![variable-naming-conflicts](./images/variable-naming-conflicts.drawio.svg)