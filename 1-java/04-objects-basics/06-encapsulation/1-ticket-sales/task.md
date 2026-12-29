importance: 5

---

# Ticket sales

Write a class `Event` for a concert with a fixed number of seats.

- The constructor takes a name and a capacity (must be positive).
- `sell(int tickets)` sells tickets. It throws an exception for zero or negative numbers, and when there aren't enough seats left.
- `getName()` and `getAvailable()` return the name and the number of seats left.

No code outside the class should be able to change how many tickets are sold except through `sell`.

```java
Event concert = new Event("Jazz night", 100);
concert.sell(60);
concert.sell(30);
System.out.println(concert.getName() + ": " + concert.getAvailable() + " left");   // Jazz night: 10 left
concert.sell(20);   // should throw: only 10 tickets left
```
