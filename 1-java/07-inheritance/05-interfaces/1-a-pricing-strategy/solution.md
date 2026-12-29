```java
public interface DiscountPolicy {
    double apply(double price);
}

public class NoDiscount implements DiscountPolicy {
    public double apply(double price) { return price; }
}

public class PercentOff implements DiscountPolicy {
    private final double percent;
    public PercentOff(double percent) { this.percent = percent; }
    public double apply(double price) { return price * (100 - percent) / 100; }
}

public class FlatOff implements DiscountPolicy {
    private final double amount;
    public FlatOff(double amount) { this.amount = amount; }
    public double apply(double price) { return Math.max(0, price - amount); }
}

public class Checkout {
    private final DiscountPolicy policy;
    public Checkout(DiscountPolicy policy) { this.policy = policy; }

    public double total(List<Double> prices) {
        double sum = 0;
        for (double p : prices) {
            sum += policy.apply(p);
        }
        return sum;
    }
}
```
