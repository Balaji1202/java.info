importance: 4

---

# Open for new discounts

A shop calculates discounts like this:

```java
static double finalPrice(double amount, String customerType) {
    if (customerType.equals("student")) {
        return amount * 0.9;
    } else if (customerType.equals("senior")) {
        return amount * 0.8;
    } else {
        return amount;
    }
}
```

Next month, employees will get 30% off, and more customer types are planned.

1. Which SOLID principle does this method break, and how does it show?
2. Refactor it so that adding the employee discount means adding a new class, without editing `finalPrice` or the existing discounts. Print the final price of 500 for each discount.
