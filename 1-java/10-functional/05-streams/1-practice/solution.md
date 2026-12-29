```java
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> words = List.of("stream", "java", "Lambda", "java", "collector");

        long longWords = words.stream().filter(w -> w.length() > 5).count();

        List<String> upper = words.stream()
                .map(String::toUpperCase)
                .distinct()
                .toList();

        int totalChars = words.stream().mapToInt(String::length).sum();

        System.out.println(longWords);
        System.out.println(upper);
        System.out.println(totalChars);
    }
}
```

Output:

```
3
[STREAM, JAVA, LAMBDA, COLLECTOR]
29
```

- `count()` returns a `long`.
- `map` comes before `distinct`, so `"java"` appears only once. Upper-casing first also means `"Java"` and `"java"` would count as the same word.
- `mapToInt` gives an `IntStream`, which has `sum()`.
