importance: 5

---

# Add the package and imports

A shop project has this layout:

```
src/
└── com/shop/
    ├── user/
    │   └── Customer.java
    └── billing/
        └── Invoice.java
```

`Customer.java` is complete:

```java
package com.shop.user;

public record Customer(String name) { }
```

`Invoice.java` is missing its first lines. Write them, so the file compiles:

```java
// your lines here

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
