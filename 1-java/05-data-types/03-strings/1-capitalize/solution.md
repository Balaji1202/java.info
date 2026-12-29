```java
static String capitalize(String s) {
    if (s.isEmpty()) {
        return s;
    }
    return s.substring(0, 1).toUpperCase() + s.substring(1);
}
```
