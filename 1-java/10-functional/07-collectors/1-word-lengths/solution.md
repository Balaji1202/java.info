```java
Map<Integer, List<String>> byLength = words.stream()
        .collect(Collectors.groupingBy(String::length, TreeMap::new, Collectors.toList()));
```
