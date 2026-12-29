```java
public class Main {
    interface Priced {
        double price();

        default double priceWithTax(double taxRate) {
            return price() * (1 + taxRate);
        }

        default boolean isFree() {
            return price() == 0;
        }

        static Priced free() {
            return () -> 0;
        }
    }

    record Book(String title, double price) implements Priced { }

    public static void main(String[] args) {
        Priced book = new Book("Java basics", 400);
        System.out.println(book.priceWithTax(0.05));
        System.out.println(book.isFree());

        Priced sample = Priced.free();
        System.out.println(sample.priceWithTax(0.05));
        System.out.println(sample.isFree());
    }
}
```

Output:

```
420.0
false
0.0
true
```

`priceWithTax` and `isFree` are written once, in the interface, in terms of `price()`. Every class that implements `Priced` gets them for free.

`Book` doesn't need to declare `price()` because a record automatically has an accessor method for each component. The component `price` gives it a `public double price()` method, which is exactly what the interface asks for.

`Priced` has a single abstract method, so `free()` can return a lambda, `() -> 0`, as the implementation of `price()`.
