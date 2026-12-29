```java
products.sort(Comparator
        .comparing((Product p) -> p.stock() == 0)   // false sorts before true
        .thenComparingDouble(Product::price));
```

`Boolean`'s natural order puts `false` before `true`, so products with stock (where `stock() == 0` is false) come first. The `(Product p)` type is needed here because Java can't infer it from the lambda alone in a chain.
