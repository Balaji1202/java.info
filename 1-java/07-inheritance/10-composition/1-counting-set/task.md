importance: 4

---

# The counting set

A developer wants a set that counts how many times something was added to it, so they extend `HashSet`:

```java
import java.util.HashSet;
import java.util.Collection;
import java.util.List;

public class Main {
    static class CountingSet<T> extends HashSet<T> {
        private int addAttempts = 0;

        @Override
        public boolean add(T item) {
            addAttempts++;
            return super.add(item);
        }

        @Override
        public boolean addAll(Collection<? extends T> items) {
            addAttempts += items.size();
            return super.addAll(items);
        }

        public int getAddAttempts() { return addAttempts; }
    }

    public static void main(String[] args) {
        CountingSet<String> tags = new CountingSet<>();
        tags.addAll(List.of("java", "spring", "sql"));
        System.out.println(tags.getAddAttempts());
    }
}
```

Three items were added, but it prints `6`. Why? Rewrite `CountingSet` using composition so that it counts correctly.
