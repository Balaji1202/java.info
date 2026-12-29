importance: 4

---

# Rewrite with pattern matching

This method works, but it's long and full of casts:

```java
static String describe(Object input) {
    if (input == null) {
        return "no input";
    } else if (input instanceof String) {
        String s = (String) input;
        if (s.isBlank()) {
            return "empty text";
        }
        return "text: " + s.strip();
    } else if (input instanceof Integer) {
        Integer n = (Integer) input;
        if (n < 0) {
            return "negative number: " + n;
        }
        return "number: " + n;
    } else if (input instanceof List) {
        List<?> list = (List<?>) input;
        return list.size() + " items";
    } else {
        return "unknown: " + input.getClass().getSimpleName();
    }
}
```

Rewrite it as a single `switch` expression with type patterns, `when` guards and `case null`. It should give the same results:

```java
describe("  hello ")         // "text: hello"
describe("   ")              // "empty text"
describe(-5)                 // "negative number: -5"
describe(42)                 // "number: 42"
describe(List.of("a", "b"))  // "2 items"
describe(3.5)                // "unknown: Double"
describe(null)               // "no input"
```
