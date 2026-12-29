```java
import java.util.List;

public class Main {
    public interface DiscountPolicy {
        double apply(double price);
    }

    public static class NoDiscount implements DiscountPolicy {
        @Override
        public double apply(double price) { return price; }
    }

    public static class PercentOff implements DiscountPolicy {
        private final double percent;
        public PercentOff(double percent) { this.percent = percent; }

        @Override
        public double apply(double price) { return price * (100 - percent) / 100; }
    }

    public static class FlatOff implements DiscountPolicy {
        private final double amount;
        public FlatOff(double amount) { this.amount = amount; }

        @Override
        public double apply(double price) { return Math.max(0, price - amount); }
    }

    public static class Checkout {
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

    public static void main(String[] args) {
        List<Double> cart = List.of(200.0, 50.0, 30.0);
        System.out.println(new Checkout(new NoDiscount()).total(cart));
        System.out.println(new Checkout(new PercentOff(10)).total(cart));
        System.out.println(new Checkout(new FlatOff(40)).total(cart));
    }
}
```

Output:

```
280.0
252.0
170.0
```

`Checkout` only knows about the `DiscountPolicy` interface. To support a new kind of discount, such as "buy two, get one free", you write a new class that implements `DiscountPolicy`. `Checkout` doesn't change.
