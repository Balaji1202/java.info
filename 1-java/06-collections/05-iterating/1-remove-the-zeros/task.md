importance: 5

---

# Remove the zeros

This code should remove all zero quantities from the list, but it crashes:

```java
List<Integer> quantities = new ArrayList<>(List.of(3, 0, 5, 0, 0, 2));
for (Integer q : quantities) {
    if (q == 0) {
        quantities.remove(q);
    }
}
System.out.println(quantities);
```

Why does it crash? Fix it in two ways: with `removeIf`, and with an `Iterator`. Both should print `[3, 5, 2]`.
