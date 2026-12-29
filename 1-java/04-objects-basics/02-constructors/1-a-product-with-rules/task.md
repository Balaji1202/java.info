importance: 5

---

# A product with rules

Write a class `Product` with fields `name` (`String`), `price` (`double`) and `stock` (`int`).

- A constructor `Product(String name, double price, int stock)` sets all three. It rejects a blank name and a negative price or stock by throwing an `IllegalArgumentException`.
- A second constructor `Product(String name, double price)` creates a product with a stock of 0. Don't repeat the checks: call the first constructor.

`name` and `price` should never change after the product is created.

Try it:

```java
Product pen = new Product("Pen", 25.0, 100);
Product lamp = new Product("Lamp", 899.0);
System.out.println(pen.name + ": " + pen.price + ", stock " + pen.stock);
System.out.println(lamp.name + ": " + lamp.price + ", stock " + lamp.stock);
new Product("Mug", -5.0);   // should throw
```
