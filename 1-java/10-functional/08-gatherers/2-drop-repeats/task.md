importance: 4

---

# Only the changes

A health check records a server's status every minute:

```java
List<String> statuses = List.of("UP", "UP", "DOWN", "DOWN", "DOWN", "UP", "UP");
```

Write a gatherer `dropRepeats()` that skips an item when it equals the one right before it, so you see only the changes:

```java
statuses.stream().gather(dropRepeats()).toList();   // [UP, DOWN, UP]
```

Note that `distinct()` would give `[UP, DOWN]`, which loses the fact that the server came back up.
