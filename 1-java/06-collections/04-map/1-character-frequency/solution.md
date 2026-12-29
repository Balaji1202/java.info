```java
static Map<Character, Integer> frequency(String s) {
    Map<Character, Integer> counts = new LinkedHashMap<>();
    for (char c : s.toCharArray()) {
        if (c != ' ') {
            counts.merge(c, 1, Integer::sum);
        }
    }
    return counts;
}
```

`frequency("hello world")` gives `{h=1, e=1, l=3, o=2, w=1, r=1, d=1}`.
