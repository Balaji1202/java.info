```java
public class Main {
    sealed interface Delivery permits Pickup, Standard, Express { }

    record Pickup() implements Delivery { }
    record Standard(double weightKg) implements Delivery { }
    record Express(double weightKg, boolean sameDay) implements Delivery { }

    static double shippingCost(Delivery delivery) {
        return switch (delivery) {
            case Pickup p -> 0;
            case Standard s -> 40 + 10 * s.weightKg();
            case Express e when e.sameDay() -> 150 + 20 * e.weightKg();
            case Express e -> 80 + 20 * e.weightKg();
        };
    }

    public static void main(String[] args) {
        System.out.println(shippingCost(new Pickup()));
        System.out.println(shippingCost(new Standard(2)));
        System.out.println(shippingCost(new Express(2, false)));
        System.out.println(shippingCost(new Express(2, true)));
    }
}
```

Output:

```
0.0
60.0
120.0
190.0
```

Because `Delivery` is sealed, the compiler knows every possible kind of delivery, so the `switch` doesn't need a `default`. The `when e.sameDay()` guard picks out same-day express before the plain `Express` case.

If someone adds `record Drone() implements Delivery { }` to the `permits` list, `shippingCost` stops compiling:

```
error: the switch expression does not cover all possible input values
```

That's the point. The compiler finds every place that needs a price for drone delivery. With a `default` branch, drone deliveries would silently get whatever the default returns.
