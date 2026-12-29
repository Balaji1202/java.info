```
false
true
true
false
Exception in thread "main" java.lang.NullPointerException
```

- `a == b` is `false`: `a` and `b` are two different `Integer` objects, and 1000 is outside the cached range of −128 to 127.
- `a == c` is `true`: when one side is a primitive `int`, Java unboxes `a` and compares the numbers.
- `a.equals(b)` is `true`: `equals` compares the values.
- `big.equals(10)` is `false`: `10` is boxed to an `Integer`, not a `Long`, and an `Integer` is never equal to a `Long`, even with the same value. `big.equals(10L)` would be `true`.
- `stock.get("lamp")` returns `null`, and unboxing `null` into an `int` throws a `NullPointerException`. Use `stock.getOrDefault("lamp", 0)` instead.
