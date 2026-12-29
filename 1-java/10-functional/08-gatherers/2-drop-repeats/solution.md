```java
import java.util.List;
import java.util.Objects;
import java.util.stream.Gatherer;

public class Main {
    static <T> Gatherer<T, ?, T> dropRepeats() {
        class Previous { T value; boolean seen; }
        return Gatherer.ofSequential(
                Previous::new,
                Gatherer.Integrator.ofGreedy((prev, item, downstream) -> {
                    if (prev.seen && Objects.equals(prev.value, item)) {
                        return true;                 // a repeat: skip it, keep going
                    }
                    prev.seen = true;
                    prev.value = item;
                    return downstream.push(item);
                }));
    }

    public static void main(String[] args) {
        List<String> statuses = List.of("UP", "UP", "DOWN", "DOWN", "DOWN", "UP", "UP");
        System.out.println(statuses.stream().gather(dropRepeats()).toList());   // [UP, DOWN, UP]
    }
}
```

The state remembers the previous item. The `seen` flag tells "no previous item yet" apart from "the previous item was `null`", and `Objects.equals` compares safely even when items are `null`.

The integrator never stops the stream by itself, so `ofGreedy` is the right choice.
