importance: 5

---

# Tidy the product catalog

You have a mutable list of products:

```java
record Product(String name, double price) { }

List<Product> products = new ArrayList<>(List.of(
        new Product("Keyboard", 1500),
        new Product("Mouse", 600),
        new Product("Cable", 150),
        new Product("Monitor", 9000),
        new Product("Mouse pad", 150)));
```

Using one lambda per step:

1. remove every product cheaper than 200,
2. sort the rest from cheapest to most expensive,
3. print each one as `name price`.
