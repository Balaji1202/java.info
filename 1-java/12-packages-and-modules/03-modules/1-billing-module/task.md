importance: 3

---

# Declare a billing module

A module called `com.example.billing` has two packages:

- `com.example.billing.api`, with the `BillingService` class other modules should use,
- `com.example.billing.internal`, with helper classes nobody else should touch.

Its code uses `java.net.http.HttpClient` to download tax rates.

1. Write its `module-info.java`.
2. Another module, `com.example.app`, contains `import com.example.billing.internal.TaxTable;`. Its `module-info.java` says `requires com.example.billing;`. What happens when you compile it?
