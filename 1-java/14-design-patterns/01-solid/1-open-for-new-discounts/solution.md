1. It breaks the **open/closed principle**. Every new customer type means editing this method and adding another branch, so working code keeps getting changed, and the method keeps growing. A typo in `"senoir"` also silently falls through to "no discount".

2. Put the varying part behind an interface, with one class per discount:

```java
import java.util.List;

public class Main {
    interface Discount {
        double apply(double amount);
    }

    static class NoDiscount implements Discount {
        public double apply(double amount) { return amount; }
    }

    static class StudentDiscount implements Discount {
        public double apply(double amount) { return amount * 0.9; }
    }

    static class SeniorDiscount implements Discount {
        public double apply(double amount) { return amount * 0.8; }
    }

    // the new requirement: a new class, no existing code edited
    static class EmployeeDiscount implements Discount {
        public double apply(double amount) { return amount * 0.7; }
    }

    static double finalPrice(double amount, Discount discount) {
        return discount.apply(amount);
    }

    public static void main(String[] args) {
        for (Discount d : List.of(new NoDiscount(), new StudentDiscount(),
                                  new SeniorDiscount(), new EmployeeDiscount())) {
            System.out.println(d.getClass().getSimpleName() + ": " + finalPrice(500, d));
        }
    }
}
```

Output:

```
NoDiscount: 500.0
StudentDiscount: 450.0
SeniorDiscount: 400.0
EmployeeDiscount: 350.0
```

`EmployeeDiscount` is a new class; nothing else changed. `finalPrice` doesn't even know which discounts exist.

Since `Discount` has a single method, the discounts could also be lambdas, such as `Discount student = amount -> amount * 0.9;`. And if the list of customer types is fixed and rarely changes, an enum is a fine, simpler alternative. Don't add an interface until the variation actually shows up.
