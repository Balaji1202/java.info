Use a `ConcurrentHashMap` and its atomic `merge` method:

```java
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {
        List<String> pages = List.of(
                "/home", "/cart", "/home", "/checkout",
                "/home", "/cart", "/home", "/product/42");

        Map<String, Integer> hits = new ConcurrentHashMap<>();

        try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
            for (String page : pages) {
                pool.submit(() -> hits.merge(page, 1, Integer::sum));
            }
        }   // waits for all tasks

        System.out.println(new TreeMap<>(hits));
    }
}
```

Output:

```
{/cart=2, /checkout=1, /home=4, /product/42=1}
```

- `merge(page, 1, Integer::sum)` puts 1 if the page isn't in the map yet, and otherwise adds 1 to the old count. It does this as one atomic step, so two threads counting the same page can't lose an update.
- A `get` followed by a `put` would be a race, even on a `ConcurrentHashMap`: two threads could both read 3 and both write 4.
- Closing the executor waits for every task, so all counts are in the map before we print them.
- `new TreeMap<>(hits)` copies the counts into a sorted map, only to make the output predictable.
