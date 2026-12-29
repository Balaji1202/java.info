```java
public class Main {
    static final ScopedValue<String> USER = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.where(USER, "asha").run(Main::checkout);
        ScopedValue.where(USER, "ravi").run(Main::browse);
    }

    static void checkout() { audit("opened cart"); audit("paid"); }
    static void browse()   { audit("opened cart"); }

    static void audit(String action) {
        System.out.println(USER.get() + ": " + action);
    }
}
```

Each `where(...).run(...)` binds `USER` only while its block runs, so `audit` sees `"asha"` during `checkout` and `"ravi"` during `browse`.

Called outside any binding, `USER.get()` throws a `NoSuchElementException`. If `audit` should work outside a request too, use `USER.orElse("system")` instead of `get()`.
