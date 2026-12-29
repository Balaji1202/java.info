1. `b.contains` checks up to `m` items, and it runs once for each of the `n` items in `a`. So it's O(n × m). For two lists of 100,000 emails, that's up to ten billion comparisons.

2. Put `b` into a `HashSet` first. Building the set is O(m), and each lookup is O(1), so the loop is O(n):

```java
static List<String> common(List<String> a, List<String> b) {
    Set<String> inB = new HashSet<>(b);
    List<String> result = new ArrayList<>();
    for (String email : a) {
        if (inB.contains(email)) {
            result.add(email);
        }
    }
    return result;
}
```
