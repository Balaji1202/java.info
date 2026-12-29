```java
public class Main {
    static int parseOrDefault(String text, int fallback) {
        if (text == null) {
            return fallback;
        }
        try {
            return Integer.parseInt(text.strip());
        } catch (NumberFormatException e) {
            return fallback;
        }
    }

    public static void main(String[] args) {
        System.out.println(parseOrDefault("42", 0));
        System.out.println(parseOrDefault(" 7 ", 0));
        System.out.println(parseOrDefault("abc", -1));
        System.out.println(parseOrDefault(null, -1));
    }
}
```

Output:

```
42
7
-1
-1
```

Checking for `null` first is clearer than relying on exceptions. (Without the check, `text.strip()` would throw a `NullPointerException`, which the `catch` above doesn't handle.)

`strip()` removes surrounding spaces, so `" 7 "` is accepted too.
