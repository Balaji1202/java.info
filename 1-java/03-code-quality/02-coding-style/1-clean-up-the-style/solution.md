```java
public class TicketOrder {
    static final int MAX_TICKETS_PER_ORDER = 5;

    static int calculateTotal(int ticketPrice, int quantity) {
        int allowedQuantity = Math.min(quantity, MAX_TICKETS_PER_ORDER);
        return ticketPrice * allowedQuantity;
    }

    public static void main(String[] args) {
        int total = calculateTotal(250, 7);
        System.out.println(total);
    }
}
```

```
1250
```

What changed:

- **Class name**: `TicketOrder` in `PascalCase`, saved as `TicketOrder.java`. `main_program` says nothing about what the program does.
- **Method name**: `calculateTotal` in `camelCase`, starting with a verb, instead of `CalcTotal`.
- **Parameter and variable names**: `ticketPrice`, `quantity` and `total` instead of `P`, `q` and `x`.
- **Magic number**: `5` became the constant `MAX_TICKETS_PER_ORDER`, so the rule explains itself.
- **Formatting**: the opening brace is on the same line as the method, there are spaces around operators and after `if`, and there's one statement per line.
- **No changing parameters**: instead of overwriting `q`, a new variable `allowedQuantity` holds the limited value. `Math.min` expresses "at most 5" directly.
