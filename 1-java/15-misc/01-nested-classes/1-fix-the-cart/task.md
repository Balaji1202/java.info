importance: 4

---

# Fix the cart

This program doesn't compile:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    class Item {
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

```
error: non-static variable this cannot be referenced from a static context
```

Why not? Fix it.
