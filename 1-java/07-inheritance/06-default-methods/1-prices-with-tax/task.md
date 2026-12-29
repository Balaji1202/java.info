importance: 4

---

# Prices with tax

Write an interface `Priced` with:

- one abstract method, `double price()`,
- a default method `double priceWithTax(double taxRate)`, where a `taxRate` of `0.05` means 5%,
- a default method `boolean isFree()`,
- a static method `Priced free()` that returns something that costs nothing.

Then make this work:

```java
record Book(String title, double price) implements Priced { }

Priced book = new Book("Java basics", 400);
System.out.println(book.priceWithTax(0.05));   // 420.0
System.out.println(book.isFree());             // false

Priced sample = Priced.free();
System.out.println(sample.isFree());           // true
```

Why doesn't `Book` need to declare a `price()` method?
