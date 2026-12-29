importance: 4

---

# Clamp a value

Write a generic method `clamp(value, min, max)` that returns:

- `min` if `value` is less than `min`,
- `max` if `value` is greater than `max`,
- `value` otherwise.

It should work for any type that can be compared with itself, such as numbers and strings.

```java
clamp(150, 0, 100)    // 100
clamp(-3, 0, 100)     // 0
clamp("m", "a", "k")  // "k"
clamp(5.5, 1.0, 5.0)  // 5.0
```
