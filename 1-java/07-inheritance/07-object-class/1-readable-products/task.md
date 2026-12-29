importance: 4

---

# Readable products

Printing a product gives something unhelpful:

```java
class Product {
    private final String name;
    private final double price;

    Product(String name, double price) {
        this.name = name;
        this.price = price;
    }
}

System.out.println(new Product("Desk lamp", 899.0));   // Product@5ca881b5
```

Override `toString` so that it prints `Product[name=Desk lamp, price=899.0]`.

Then add a subclass `DigitalProduct extends Product` (with no `toString` of its own). Make sure a digital product prints as `DigitalProduct[...]`, not `Product[...]`, without writing a second `toString`.
