```java
private static final Pattern HASHTAG = Pattern.compile("#(\\w+)");

static List<String> hashtags(String text) {
    return HASHTAG.matcher(text).results()
            .map(m -> m.group(1))
            .toList();
}
```
