```java
private static final Pattern DMY = Pattern.compile("\\b(\\d{2})/(\\d{2})/(\\d{4})\\b");

static String toIsoDates(String text) {
    return DMY.matcher(text).replaceAll("$3-$2-$1");
}
```

The three groups capture the day, month and year. In the replacement, `$1`, `$2` and `$3` insert what each group matched, so `$3-$2-$1` puts them back in the opposite order.

`\b` at both ends makes sure the date isn't part of a longer number, so `115/03/20261` is left alone.

The same works with named groups, which read better once a pattern has several:

```java
Pattern.compile("\\b(?<day>\\d{2})/(?<month>\\d{2})/(?<year>\\d{4})\\b")
        .matcher(text)
        .replaceAll("${year}-${month}-${day}");
```
