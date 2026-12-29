importance: 5

---

# Balanced brackets

Write `static boolean isBalanced(String text)` that checks whether the brackets `()`, `[]` and `{}` in a piece of text are balanced: every opening bracket has a matching closing bracket of the same kind, in the right order. Other characters are ignored.

```java
isBalanced("list.get(scores[i])")   // true
isBalanced("{ [ ( ) ] }")           // true
isBalanced("(]")                    // false
isBalanced("(()")                   // false
isBalanced("())(")                  // false
```

Hint: use an `ArrayDeque` as a stack.
