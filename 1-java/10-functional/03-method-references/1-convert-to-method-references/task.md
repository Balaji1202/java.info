importance: 3

---

# Convert to method references

Rewrite each lambda as a method reference where possible. Which one can't be converted, and why?

```java
record Customer(String name) { }

Function<String, Integer> toNumber = s -> Integer.parseInt(s);
Function<String, String> clean = s -> s.strip();
Function<String, Customer> toCustomer = name -> new Customer(name);
Supplier<List<Customer>> newList = () -> new ArrayList<>();
Function<Customer, String> greeting = c -> "Dear " + c.name();
BiFunction<Integer, Integer, Integer> larger = (a, b) -> Math.max(a, b);
```
