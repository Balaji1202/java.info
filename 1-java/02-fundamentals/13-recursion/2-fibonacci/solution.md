The direct recursive version:

```java
static long fib(int n) {
    if (n < 2) {
        return n;
    }
    return fib(n - 1) + fib(n - 2);
}
```

It's slow because it recomputes the same values again and again. `fib(45)` calls `fib(44)` and `fib(43)`, but `fib(44)` also calls `fib(43)`, and so on. The number of calls grows about 1.6 times with each step of `n`: more than three billion calls for `fib(45)`.

A loop computes each number once:

```java
static long fib(int n) {
    long a = 0, b = 1;
    for (int i = 0; i < n; i++) {
        long next = a + b;
        a = b;
        b = next;
    }
    return a;
}
```

This is a good example of why it's worth thinking about how much work an algorithm does. See [Algorithmic complexity](info:complexity).
