It throws a `ConcurrentModificationException`: the for-each loop's hidden iterator notices that the list was changed by something other than itself.

The fixes:

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> quantities = new ArrayList<>(List.of(3, 0, 5, 0, 0, 2));
        quantities.removeIf(q -> q == 0);
        System.out.println(quantities);

        List<Integer> quantities2 = new ArrayList<>(List.of(3, 0, 5, 0, 0, 2));
        Iterator<Integer> it = quantities2.iterator();
        while (it.hasNext()) {
            if (it.next() == 0) {
                it.remove();
            }
        }
        System.out.println(quantities2);
    }
}
```

Output:

```
[3, 5, 2]
[3, 5, 2]
```

- `removeIf` does the looping and removing for you, safely. It's the simplest choice.
- With an explicit `Iterator`, `it.remove()` removes the item that `next()` just returned. The iterator itself makes the change, so it isn't surprised by it.
