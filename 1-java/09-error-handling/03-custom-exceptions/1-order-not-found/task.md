importance: 4

---

# Order not found

Write an unchecked exception `OrderNotFoundException`. It stores the ID of the missing order (a `long`), offers it through `getOrderId()`, and has the message `Order <id> not found`.

Then write an `OrderService` with a method `Order find(long id)` that looks the order up in a `Map<Long, Order>` and throws your exception when it's missing. Use:

```java
record Order(long id, String customer, double total) { }
```

Calling `find` for orders 2 (which exists) and 7 (which doesn't), and catching the exception, should print:

```
Found: Order[id=2, customer=Ravi, total=99.5]
Order 7 not found (id 7)
```
