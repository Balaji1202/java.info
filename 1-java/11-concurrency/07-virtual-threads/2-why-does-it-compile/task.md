importance: 3

---

# Why does this compile?

This compiles:

```java
executor.submit(() -> {
    Thread.sleep(1000);
    return 42;
});
```

But this doesn't:

```java
executor.submit(() -> {
    Thread.sleep(1000);
});
```

```
error: unreported exception InterruptedException; must be caught or declared to be thrown
```

Why? And how would you fix the second one, if the task really has nothing to return?
