```java
public class Main {
    public static void main(String[] args) {
        Order a = new Order("Asha");
        Order b = new Order("Ravi");
        Order c = new Order("Meera");

        System.out.println(a.getId() + " " + a.getCustomer());
        System.out.println(b.getId() + " " + b.getCustomer());
        System.out.println(c.getId() + " " + c.getCustomer());
    }
}

class Order {
    private static int nextNumber = 1001;   // shared by all orders

    private final String id;                // one per order
    private final String customer;

    public Order(String customer) {
        this.id = "ORD-" + nextNumber;
        nextNumber++;
        this.customer = customer;
    }

    public String getId() {
        return id;
    }

    public String getCustomer() {
        return customer;
    }
}
```

The counter `nextNumber` must be `static`: there's one copy shared by all orders, so each constructor call sees the number left by the previous one. The `id` is an ordinary field, because each order has its own.

If `nextNumber` weren't static, every order would get its own counter starting at 1001, and every ID would be `ORD-1001`.
