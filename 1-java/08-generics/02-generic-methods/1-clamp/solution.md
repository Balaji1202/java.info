```java
public class Main {
    static <T extends Comparable<T>> T clamp(T value, T min, T max) {
        if (value.compareTo(min) < 0) {
            return min;
        }
        if (value.compareTo(max) > 0) {
            return max;
        }
        return value;
    }

    public static void main(String[] args) {
        System.out.println(clamp(150, 0, 100));
        System.out.println(clamp(-3, 0, 100));
        System.out.println(clamp("m", "a", "k"));
        System.out.println(clamp(5.5, 1.0, 5.0));
    }
}
```

Output:

```
100
0
k
5.0
```

The bound `T extends Comparable<T>` lets the method call `compareTo`, and Java infers `T` from the arguments: `Integer`, `String` and `Double` are all comparable with themselves.

A call such as `clamp(new Object(), new Object(), new Object())` doesn't compile, because `Object` isn't `Comparable`.
