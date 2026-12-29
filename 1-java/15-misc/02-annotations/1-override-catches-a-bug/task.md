importance: 4

---

# What @Override catches

This class is meant to make two products with the same SKU equal:

```java
public class Main {
    static class Product {
        final String sku;

        Product(String sku) { this.sku = sku; }

        @Override
        public boolean equals(Product other) {
            return sku.equals(other.sku);
        }
    }

    public static void main(String[] args) {
        System.out.println(new Product("PEN-01").equals(new Product("PEN-01")));
    }
}
```

It doesn't compile:

```
error: method does not override or implement a method from a supertype
```

1. What's wrong?
2. What would happen if you deleted `@Override` to make the error go away?
3. Fix it properly.
