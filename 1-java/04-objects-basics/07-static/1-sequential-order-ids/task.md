importance: 5

---

# Sequential order IDs

Every new `Order` should get its own ID: the first order created is `ORD-1001`, the next `ORD-1002`, and so on.

Write the `Order` class with a constructor that takes the customer's name, and getters `getId()` and `getCustomer()`.

```java
Order a = new Order("Asha");
Order b = new Order("Ravi");
Order c = new Order("Meera");
System.out.println(a.getId() + " " + a.getCustomer());   // ORD-1001 Asha
System.out.println(b.getId() + " " + b.getCustomer());   // ORD-1002 Ravi
System.out.println(c.getId() + " " + c.getCustomer());   // ORD-1003 Meera
```
