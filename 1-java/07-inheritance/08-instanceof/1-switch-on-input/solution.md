```java
import java.util.List;

public class Main {
    static String describe(Object input) {
        return switch (input) {
            case null -> "no input";
            case String s when s.isBlank() -> "empty text";
            case String s -> "text: " + s.strip();
            case Integer n when n < 0 -> "negative number: " + n;
            case Integer n -> "number: " + n;
            case List<?> list -> list.size() + " items";
            default -> "unknown: " + input.getClass().getSimpleName();
        };
    }

    public static void main(String[] args) {
        System.out.println(describe("  hello "));
        System.out.println(describe("   "));
        System.out.println(describe(-5));
        System.out.println(describe(42));
        System.out.println(describe(List.of("a", "b")));
        System.out.println(describe(3.5));
        System.out.println(describe(null));
    }
}
```

Output:

```
text: hello
empty text
negative number: -5
number: 42
2 items
unknown: Double
no input
```

Each `case` checks the type and creates a typed variable in one step, so there are no casts. The checks that used to be nested `if`s become `when` guards.

Order matters: `case String s when s.isBlank()` must come before `case String s`. The other way round, the plain `String` case would match every string first, so the guarded case could never run. The compiler rejects that order: `this case label is dominated by a preceding case label`.
