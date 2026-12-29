```
bye hi!
```

`a` and `b` first point to the same builder, so `b.append("!")` changes it to `hi!`. Then `a` is pointed at a brand-new builder, which doesn't affect `b`.
