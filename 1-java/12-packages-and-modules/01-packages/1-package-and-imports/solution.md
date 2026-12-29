```java
package com.shop.billing;

import com.shop.user.Customer;
import java.time.LocalDate;
import java.util.List;

public class Invoice {
    private final Customer customer;
    private final LocalDate issuedOn;
    private final List<String> lines;

    public Invoice(Customer customer, LocalDate issuedOn, List<String> lines) {
        this.customer = customer;
        this.issuedOn = issuedOn;
        this.lines = List.copyOf(lines);
    }

    public static void main(String[] args) {
        Invoice invoice = new Invoice(new Customer("Asha"), LocalDate.of(2025, 9, 16), List.of("pen", "notebook"));
        System.out.println(invoice.customer.name() + ", " + invoice.issuedOn + ", " + invoice.lines.size() + " lines");
    }
}
```

- The `package` line must match the folder: `src/com/shop/billing/` means `com.shop.billing`.
- `Customer` lives in another package, so it needs an import.
- `LocalDate` and `List` come from the JDK packages `java.time` and `java.util`, so they need imports too.
- `String` and `System` are in `java.lang`, which is imported automatically.

Compiled and run from the `src` folder's parent, it prints:

```
Asha, 2025-09-16, 2 lines
```
