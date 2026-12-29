```java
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
```

Checking for `null` first is clearer than catching a `NullPointerException`.
