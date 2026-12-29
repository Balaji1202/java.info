`Item` is declared without `static`, so it's an **inner class**: every `Item` must belong to a `Main` object. `new Item(...)` inside an instance method would quietly use `this` as that outer object. But `main` is `static`, so there's no `this`, and the compiler complains.

`Item` doesn't use anything from `Main`, so it should be a static nested class:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static class Item {
        final String name;
        final int qty;

        Item(String name, int qty) {
            this.name = name;
            this.qty = qty;
        }
    }

    public static void main(String[] args) {
        List<Item> cart = new ArrayList<>();
        cart.add(new Item("pen", 2));
        cart.add(new Item("notebook", 1));
        System.out.println(cart.size() + " items");
    }
}
```

Output:

```
2 items
```

Even simpler, make it a record, which is always static: `record Item(String name, int qty) { }`.

Writing `new Main().new Item("pen", 2)` would also compile, but it creates a `Main` object for no reason, and every item would keep a hidden reference to it.
