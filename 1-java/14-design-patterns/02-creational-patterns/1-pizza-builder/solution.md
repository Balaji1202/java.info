```java
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

public class Main {
    public static final class Pizza {
        private final String size;
        private final List<String> toppings;
        private final boolean extraCheese;

        private Pizza(Builder b) {
            this.size = Objects.requireNonNull(b.size, "size");
            this.toppings = List.copyOf(b.toppings);
            this.extraCheese = b.extraCheese;
        }

        public static Builder builder(String size) {
            return new Builder(size);
        }

        @Override
        public String toString() {
            return size + " pizza, toppings " + toppings + (extraCheese ? ", extra cheese" : "");
        }

        public static final class Builder {
            private final String size;
            private final List<String> toppings = new ArrayList<>();
            private boolean extraCheese;

            private Builder(String size) { this.size = size; }

            public Builder topping(String t) { toppings.add(t); return this; }
            public Builder extraCheese() { extraCheese = true; return this; }

            public Pizza build() { return new Pizza(this); }
        }
    }

    public static void main(String[] args) {
        Pizza p1 = Pizza.builder("large")
                .topping("mushroom")
                .topping("olive")
                .extraCheese()
                .build();
        Pizza p2 = Pizza.builder("small").build();

        System.out.println(p1);
        System.out.println(p2);
    }
}
```

Output:

```
large pizza, toppings [mushroom, olive], extra cheese
small pizza, toppings []
```

- The size is required, so it's a parameter of `builder(...)` rather than an optional builder method. You can't forget it.
- The builder collects toppings in a mutable `ArrayList`; the constructor copies them with `List.copyOf`, so the pizza's list can't change, even if someone keeps using the builder afterwards.
- All of `Pizza`'s fields are `final`, its constructor is private, and the class is `final`. The only way to make one is through the builder.
