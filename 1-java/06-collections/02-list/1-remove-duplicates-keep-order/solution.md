```java
static List<String> unique(List<String> items) {
    List<String> result = new ArrayList<>();
    for (String item : items) {
        if (!result.contains(item)) {
            result.add(item);
        }
    }
    return result;
}
```

This works but is slow for long lists, because `contains` on a list checks every item. In the next article you'll see a faster version with a `LinkedHashSet`.
