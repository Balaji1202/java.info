```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        new Order("Asha")
                .add("pen", 2)
                .add("notebook", 1)
                .add("eraser", 3)
                .print();
    }
}

class Order {
    private final String customer;
    private final List<String> lines = new ArrayList<>();

    Order(String customer) {
        this.customer = customer;
    }

    Order add(String item, int quantity) {
        lines.add(quantity + " x " + item);
        return this;
    }

    void print() {
        System.out.println("Order for " + customer + ":");
        for (String line : lines) {
            System.out.println("  " + line);
        }
    }
}
```

The trick is in `add`: after recording the line, it returns `this`, the order it was called on. So `new Order("Asha").add("pen", 2)` is again that same `Order`, and you can call `.add(...)` on it, and so on. `print` returns `void`, so it has to come last in the chain.
