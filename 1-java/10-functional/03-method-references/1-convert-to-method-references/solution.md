```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.BiFunction;
import java.util.function.Function;
import java.util.function.Supplier;

public class Main {
    record Customer(String name) { }

    public static void main(String[] args) {
        Function<String, Integer> toNumber = Integer::parseInt;
        Function<String, String> clean = String::strip;
        Function<String, Customer> toCustomer = Customer::new;
        Supplier<List<Customer>> newList = ArrayList::new;
        Function<Customer, String> greeting = c -> "Dear " + c.name();
        BiFunction<Integer, Integer, Integer> larger = Math::max;

        List<Customer> customers = newList.get();
        customers.add(toCustomer.apply(clean.apply("  Asha ")));
        System.out.println(customers);
        System.out.println(toNumber.apply("42") + 1);
        System.out.println(greeting.apply(customers.get(0)));
        System.out.println(larger.apply(3, 7));
    }
}
```

Output:

```
[Customer[name=Asha]]
43
Dear Asha
7
```

- `Integer::parseInt` and `Math::max` are static methods.
- `String::strip` calls `strip` on the argument itself.
- `Customer::new` and `ArrayList::new` are constructors.
- `greeting` stays a lambda. It doesn't just call one method; it also adds `"Dear "` in front. There's no existing method that does exactly that.
