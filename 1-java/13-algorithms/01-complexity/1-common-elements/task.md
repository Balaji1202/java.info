importance: 5

---

# Common elements

This method returns the emails that appear in both lists:

```java
static List<String> common(List<String> a, List<String> b) {
    List<String> result = new ArrayList<>();
    for (String email : a) {
        if (b.contains(email)) {
            result.add(email);
        }
    }
    return result;
}
```

1. What is its complexity, if `a` has `n` items and `b` has `m`?
2. Rewrite it to be O(n + m).
