importance: 4

---

# Better comments

Here's a method from a sign-up form:

```java
public class Passwords {
    // check password
    public static boolean check(String p) {
        // if p is null return false
        if (p == null) {
            return false;
        }
        // 12 because the security team requires it for all new accounts
        return p.length() >= 12;
    }
}
```

Improve it:

1. Delete the comments that only repeat what the code says.
2. Give the method and its parameter names that make those comments unnecessary.
3. Replace the number `12` with a named constant, and keep the useful *why* information from its comment.
4. Add a Javadoc comment to the method with `@param` and `@return`.
