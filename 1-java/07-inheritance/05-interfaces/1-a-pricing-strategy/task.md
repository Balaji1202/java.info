importance: 5

---

# A pricing strategy

Create an interface `DiscountPolicy` with a method `double apply(double price)`. Implement `NoDiscount`, `PercentOff` (taking a percentage in its constructor) and `FlatOff` (taking an amount, never going below 0). Write a `Checkout` class that receives a `DiscountPolicy` in its constructor and has `double total(List<Double> prices)`.
