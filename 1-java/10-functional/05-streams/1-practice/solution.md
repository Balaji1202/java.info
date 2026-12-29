```java
long longWords = words.stream().filter(w -> w.length() > 5).count();

List<String> upper = words.stream()
        .map(String::toUpperCase)
        .distinct()
        .toList();

int totalChars = words.stream().mapToInt(String::length).sum();
```
