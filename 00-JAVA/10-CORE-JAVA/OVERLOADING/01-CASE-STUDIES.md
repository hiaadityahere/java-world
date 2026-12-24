# Case -1 Automatic promotion in Overloading
While resolving overloaded methods, if exact matched method is not available then, we won't get any compile-time error immediately. First it will promote argument to the next-level and check whether matched method is available or not. If match method is available then it will be considered and if matched method is not available then compiler promotes argument once again to the next level. This process will be continued until all possible promotions. Still if matched method is not available then we will get Compile-Time error. The following are all possible promotion in overloading.
![automatic-promotion](./images/automatic-promotion.drawio.svg)
This process is called **Automatic Promotion in Overloading**.
![automatic-promotion-example-code](./images/automatic-promotion-example-code.drawio.svg)
# Case - 2 
![](./images/automatic-promotion-example-2-code.drawio.svg)

>[!NOTE]
>While resolving overloaded methods, compiler will always give the preference for child type argument when compared with parent type argument.
# Case - 3
![[Pasted image 20261112142150.png]]
# Case - 4
![[Pasted image 20261112142856.png]]
# Case - 5
![[Pasted image 20261112143139.png]]
In General, Var-args method will get least priority means if no other method matched then only var-args method will get chance. it is exactly same as default case inside switch.
# Case - 6
![[Pasted image 20261112144655.png]]
- In Overloading, Method resolution always takes care by compiler based on reference type.
- In Overloading, runtime object won't play any role.
# Case - 7 (Between Parent and Child classes (through inheritance))
![[Pasted image 20261112153835.png]]

# Case - 8 (Similar to Case - 7) - Between Grandparent, Parent and Child classes (multilevel inheritance).
![[Pasted image 20261112154750.png]]

| #   | Parent         | Child               | Result      |
| --- | -------------- | ------------------- | ----------- |
| 1   | `display(int)` | `display(String)`   | Overloading |
| 2   | `display(int)` | `display(int)`      | Overriding  |
| 3   | `display(int)` | `display(int, int)` | Overloading |
# Case - 9 (Within an abstract class)
![[Pasted image 20261112155906.png]]
# Case - 10 (Within an interface (including default and static methods)
![[Pasted image 20261112161410.png]]