```java
import java.util.List;
import java.util.stream.Gatherers;
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) {
        List<Integer> ids = IntStream.rangeClosed(101, 110).boxed().toList();

        ids.stream()
                .gather(Gatherers.windowFixed(4))
                .forEach(batch -> System.out.println("INSERT " + batch));
    }
}
```

`windowFixed(4)` groups the IDs into lists of 4. The last list holds what's left, so it has only 2 items. Each batch is a `List<Integer>`, and printing a list gives the `[...]` form.
