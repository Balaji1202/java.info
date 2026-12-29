```java
public class Main {
    record Pair<A, B>(A first, B second) {
        public Pair<B, A> swap() {
            return new Pair<>(second, first);
        }
    }

    public static void main(String[] args) {
        Pair<String, Integer> stock = new Pair<>("apples", 12);
        Pair<Integer, String> swapped = stock.swap();

        System.out.println(stock);
        System.out.println(swapped);
        int count = swapped.first();   // no cast needed
        System.out.println(count + 1);
    }
}
```

Output:

```
Pair[first=apples, second=12]
Pair[first=12, second=apples]
13
```

The return type is `Pair<B, A>`: the same type parameters, in the opposite order. Inside the record, `A` and `B` stand for whatever types the pair was created with, so for a `Pair<String, Integer>`, `swap()` returns a `Pair<Integer, String>`.

Because the compiler knows the types, `swapped.first()` is an `Integer`, and it can be assigned to an `int` without a cast.
