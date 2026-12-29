`List<Double>` is not a `List<Number>`: generic types are invariant, so the compiler reports:

```
error: incompatible types: List<Double> cannot be converted to List<Number>
```

`total` only **reads** numbers from the list, so it's a producer: use `? extends Number`. `addDefaultQuantities` only **writes** integers into the list, so it's a consumer: use `? super Integer`. That's PECS.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static double total(List<? extends Number> prices) {
        double sum = 0;
        for (Number p : prices) {
            sum += p.doubleValue();
        }
        return sum;
    }

    static void addDefaultQuantities(List<? super Integer> target) {
        target.add(1);
        target.add(5);
        target.add(10);
    }

    public static void main(String[] args) {
        List<Double> cart = List.of(19.99, 5.01);
        List<Integer> quantities = List.of(3, 4);
        System.out.println(total(cart));
        System.out.println(total(quantities));

        List<Number> numbers = new ArrayList<>();
        addDefaultQuantities(numbers);
        System.out.println(numbers);
    }
}
```

Output:

```
25.0
7.0
[1, 5, 10]
```

Inside `total`, you can't add anything to `prices`, and inside `addDefaultQuantities`, reading from `target` only gives you `Object`. Each method gets exactly the access it needs.
