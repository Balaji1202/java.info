```java
public class Main {
    public static void main(String[] args) {
        Product pen = new Product("Pen", 25.0, 100);
        Product lamp = new Product("Lamp", 899.0);
        System.out.println(pen.name + ": " + pen.price + ", stock " + pen.stock);
        System.out.println(lamp.name + ": " + lamp.price + ", stock " + lamp.stock);

        try {
            new Product("Mug", -5.0);
        } catch (IllegalArgumentException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}

class Product {
    final String name;
    final double price;
    int stock;

    Product(String name, double price, int stock) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("name is required");
        }
        if (price < 0) {
            throw new IllegalArgumentException("price can't be negative");
        }
        if (stock < 0) {
            throw new IllegalArgumentException("stock can't be negative");
        }
        this.name = name;
        this.price = price;
        this.stock = stock;
    }

    Product(String name, double price) {
        this(name, price, 0);
    }
}
```

Output:

```
Pen: 25.0, stock 100
Lamp: 899.0, stock 0
Error: price can't be negative
```

- `name` and `price` are `final`, so the compiler makes sure they're assigned exactly once, in the constructor.
- `this(name, price, 0)` sends the two-argument call to the three-argument constructor. All the checks live in one place, so they can't get out of sync.
- `new Product("Mug", -5.0)` also goes through the checks, which is why it fails.
