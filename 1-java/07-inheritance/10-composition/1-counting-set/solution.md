`HashSet` doesn't have its own `addAll`. It inherits one that works by calling `add` for each item. So our `addAll` adds 3, then calls `super.addAll`, which calls our overridden `add` three times, adding 3 more.

Nothing in `HashSet`'s public documentation promises that `addAll` uses `add`. That's an internal detail, and our subclass broke because it depended on it. This is the fragile base class problem from the article.

With composition, `CountingSet` holds a `HashSet` and delegates to it. Whatever the set does internally can't call back into our methods:

```java
import java.util.Collection;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class Main {
    static class CountingSet<T> {
        private final Set<T> items = new HashSet<>();
        private int addAttempts = 0;

        public boolean add(T item) {
            addAttempts++;
            return items.add(item);
        }

        public boolean addAll(Collection<? extends T> newItems) {
            addAttempts += newItems.size();
            return items.addAll(newItems);
        }

        public boolean contains(T item) { return items.contains(item); }
        public int size() { return items.size(); }
        public int getAddAttempts() { return addAttempts; }
    }

    public static void main(String[] args) {
        CountingSet<String> tags = new CountingSet<>();
        tags.addAll(List.of("java", "spring", "sql"));
        tags.add("java");
        System.out.println(tags.getAddAttempts());
        System.out.println(tags.size());
    }
}
```

Output:

```
4
3
```

There were 4 add attempts (`java` was added twice), and the set holds 3 distinct tags.

As a bonus, the set's other methods, like `remove` and `clear`, are no longer exposed. If `CountingSet` needs them, we add them on purpose.
