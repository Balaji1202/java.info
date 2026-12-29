importance: 4

---

# Refactor to strategies

Tax depends on the product category:

```java
static double totalWithTax(String category, double amount) {
    double tax;
    switch (category) {
        case "food":
            tax = amount * 0.05;
            break;
        case "electronics":
            tax = amount * 0.18;
            break;
        case "books":
            tax = 0;
            break;
        default:
            throw new IllegalArgumentException("Unknown category: " + category);
    }
    return amount + tax;
}
```

Refactor it using the **strategy** pattern: one `TaxRule` per category, looked up by name. Adding a category should mean adding one entry, not editing the method. Check that these calls still work:

```java
System.out.println(totalWithTax("food", 200));          // 210.0
System.out.println(totalWithTax("electronics", 1000));  // 1180.0
System.out.println(totalWithTax("books", 350));         // 350.0
```
