```java
public class Passwords {
    /** Minimum length for new passwords, as required by the security team. */
    static final int MIN_PASSWORD_LENGTH = 12;

    /**
     * Checks whether a password is long enough to be accepted for a new account.
     *
     * @param password the password to check; may be {@code null}
     * @return {@code true} if the password has at least
     *         {@link #MIN_PASSWORD_LENGTH} characters; {@code false} if it is
     *         shorter or {@code null}
     */
    public static boolean isLongEnough(String password) {
        if (password == null) {
            return false;
        }
        return password.length() >= MIN_PASSWORD_LENGTH;
    }

    public static void main(String[] args) {
        System.out.println(isLongEnough("hunter2"));                // false
        System.out.println(isLongEnough("correct-horse-battery"));  // true
        System.out.println(isLongEnough(null));                     // false
    }
}
```

What changed:

- `// check password` and `// if p is null return false` are gone. They only repeated the code.
- `check(p)` became `isLongEnough(password)`. The name says exactly what is checked, and `is` signals that it returns a `boolean`.
- `12` became `MIN_PASSWORD_LENGTH`. The reason for the value, "the security team requires it", is the one comment worth keeping, so it moved to the constant.
- The Javadoc says what callers need to know without reading the code, including that `null` is allowed and gives `false`. IntelliJ shows it wherever `isLongEnough` is used.
