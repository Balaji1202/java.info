importance: 4

---

# Swap a pair

Add a method `swap()` to this record:

```java
public record Pair<A, B>(A first, B second) { }
```

It returns a new pair with the two values the other way round. Think about the return type: for a `Pair<String, Integer>`, what type should `swap()` return?

```java
Pair<String, Integer> stock = new Pair<>("apples", 12);
Pair<Integer, String> swapped = stock.swap();
System.out.println(swapped);   // Pair[first=12, second=apples]
```
