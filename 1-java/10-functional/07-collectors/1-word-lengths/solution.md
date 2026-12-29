```java
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        List<String> words = List.of("tea", "coffee", "milk", "juice", "soda", "water", "cocoa");

        Map<Integer, List<String>> byLength = words.stream()
                .collect(Collectors.groupingBy(String::length, TreeMap::new, Collectors.toList()));

        System.out.println(byLength);
    }
}
```

Output:

```
{3=[tea], 4=[milk, soda], 5=[juice, water, cocoa], 6=[coffee]}
```

`groupingBy` with three arguments takes the key function, a factory for the map, and a collector for each group. Plain `groupingBy(String::length)` would also group correctly, but it returns a `HashMap`, which doesn't promise any order. `TreeMap::new` keeps the keys sorted.
