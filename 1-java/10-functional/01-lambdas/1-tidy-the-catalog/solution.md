```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    record Product(String name, double price) { }

    public static void main(String[] args) {
        List<Product> products = new ArrayList<>(List.of(
                new Product("Keyboard", 1500),
                new Product("Mouse", 600),
                new Product("Cable", 150),
                new Product("Monitor", 9000),
                new Product("Mouse pad", 150)));

        products.removeIf(p -> p.price() < 200);
        products.sort((a, b) -> Double.compare(a.price(), b.price()));
        products.forEach(p -> System.out.println(p.name() + " " + p.price()));
    }
}
```

Output:

```
Mouse 600.0
Keyboard 1500.0
Monitor 9000.0
```

- `removeIf` takes a `Predicate`: the lambda gets a product and returns `true` for the ones to remove.
- `sort` takes a `Comparator`: the lambda gets two products and returns a negative number, zero or a positive number. `Double.compare` does that for us. Writing `(int) (a.price() - b.price())` instead is a classic bug: differences smaller than 1 become 0.
- `forEach` takes a `Consumer`: the lambda gets a product and returns nothing.

The list must be mutable for `removeIf` and `sort`. That's why it's wrapped in `new ArrayList<>(...)`: calling them on the `List.of(...)` list directly would throw an `UnsupportedOperationException`.
