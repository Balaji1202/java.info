```java
import java.util.Map;

public class Main {
    static class OrderNotFoundException extends RuntimeException {
        private final long orderId;

        public OrderNotFoundException(long orderId) {
            super("Order " + orderId + " not found");
            this.orderId = orderId;
        }

        public long getOrderId() { return orderId; }
    }

    record Order(long id, String customer, double total) { }

    static class OrderService {
        private final Map<Long, Order> orders = Map.of(
                1L, new Order(1, "Asha", 250.0),
                2L, new Order(2, "Ravi", 99.5));

        public Order find(long id) {
            Order order = orders.get(id);
            if (order == null) {
                throw new OrderNotFoundException(id);
            }
            return order;
        }
    }

    public static void main(String[] args) {
        OrderService service = new OrderService();
        for (long id : new long[] {2, 7}) {
            try {
                Order order = service.find(id);
                System.out.println("Found: " + order);
            } catch (OrderNotFoundException e) {
                System.out.println(e.getMessage() + " (id " + e.getOrderId() + ")");
            }
        }
    }
}
```

Output:

```
Found: Order[id=2, customer=Ravi, total=99.5]
Order 7 not found (id 7)
```

The exception extends `RuntimeException`, so `find` doesn't need a `throws` clause, and callers that can't do anything useful about a missing order don't have to catch it.

The ID is stored in a field, not just in the message. A caller that wants to react to the missing ID, for example to show a "no such order" page or return HTTP 404, reads `getOrderId()` instead of picking the number out of a string.
