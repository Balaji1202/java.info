1. `Object.equals` takes an `Object` parameter. A method `equals(Product other)` has a different parameter type, so it doesn't override `equals`; it **overloads** it with a new, separate method. `@Override` tells the compiler "this must override something", and the compiler reports that it doesn't.

2. The program would compile, and this particular `main` would even print `true`, because the argument's type is `Product` and Java picks the overload. But collections, `Objects.equals` and frameworks call `equals(Object)`, which is still `Object`'s identity check. So `list.contains(new Product("PEN-01"))` would be `false`. Without the annotation, this bug is silent.

3. Override the real method, and `hashCode` with it:

```java
import java.util.List;
import java.util.Objects;

public class Main {
    static class Product {
        final String sku;

        Product(String sku) { this.sku = sku; }

        @Override
        public boolean equals(Object o) {
            return o instanceof Product other && sku.equals(other.sku);
        }

        @Override
        public int hashCode() {
            return Objects.hash(sku);
        }
    }

    public static void main(String[] args) {
        System.out.println(new Product("PEN-01").equals(new Product("PEN-01")));
        System.out.println(List.of(new Product("PEN-01")).contains(new Product("PEN-01")));
    }
}
```

Output:

```
true
true
```

This is why it's worth putting `@Override` on every overriding method: the compiler then checks that the method really overrides something.
