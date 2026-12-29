After erasure, both methods become `print(List items)`, so they'd have identical signatures in the bytecode. The compiler reports:

```
error: name clash: print(List<Integer>) and print(List<String>) have the same erasure
```

Overloads must differ in their parameter types *after* erasure, and here they don't. Give them different names, such as `printNames` and `printNumbers`.
