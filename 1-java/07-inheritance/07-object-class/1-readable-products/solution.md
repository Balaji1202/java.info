```java
public class Main {
    static class Product {
        private final String name;
        private final double price;

        Product(String name, double price) {
            this.name = name;
            this.price = price;
        }

        @Override
        public String toString() {
            return getClass().getSimpleName() + "[name=" + name + ", price=" + price + "]";
        }
    }

    static class DigitalProduct extends Product {
        DigitalProduct(String name, double price) { super(name, price); }
    }

    public static void main(String[] args) {
        System.out.println(new Product("Desk lamp", 899.0));
        System.out.println(new DigitalProduct("E-book", 299.0));
        System.out.println("In cart: " + new Product("Pen", 20.0));
    }
}
```

Output:

```
Product[name=Desk lamp, price=899.0]
DigitalProduct[name=E-book, price=299.0]
In cart: Product[name=Pen, price=20.0]
```

Instead of writing `"Product"` into the string, `toString` asks the object for its class with `getClass().getSimpleName()`. `getClass()` returns the **runtime** class, so for a `DigitalProduct` object it returns `DigitalProduct`, even though the method is written in `Product`.

The last line shows that string concatenation calls `toString()` automatically, just like `println` does.
