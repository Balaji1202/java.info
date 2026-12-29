importance: 4

---

# Order totals

An API returns a list of orders as JSON:

```json
[
  {"id": "ORD-1", "customer": "Asha", "total": 12.50},
  {"id": "ORD-2", "customer": "Ravi", "total": 7.25, "coupon": "SPRING"},
  {"id": "ORD-3", "customer": "Asha", "total": 30.00}
]
```

Write `static BigDecimal sumTotals(String json)` that reads the orders with Jackson and returns the sum of their totals, `49.75` here. Describe an order with a record. Some orders have extra fields, like `coupon`, that your record doesn't need.
