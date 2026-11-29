# Interface Methods
- Every methods present inside interface are always `public` and `abstract` whether we are declaring or not.
	![interface-methods](./images/interface-methods.drawio.svg)
	
- Inside interface the following method declarations are equal:
	1. `void m1();`
	2. `public void m1();`
	3. `abstract void m1();`
	4. `public abstract void m1();`
- As every interface methods are always `public` and `abstract`, we can't declare interface methods with the following modifiers:
	![method-restrictions](./images/method-restrictions.drawio.svg)
---
Which of the following method declarations are allowed inside interface?
1. `public void m1(){}`
2. `private void m1();`
3. `protected void m1();`
4. `static void m1();`
5. `public abstract native void m1();`
6. `abstract public void m1();`

Answer → 6
