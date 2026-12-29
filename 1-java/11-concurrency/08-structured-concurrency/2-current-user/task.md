importance: 4

---

# Who is logged in?

A web app has `static void audit(String action)` that prints `"<user>: <action>"`, where `<user>` is the user handling the current request.

Without adding a parameter to `audit`, make this code print:

```
asha: opened cart
asha: paid
ravi: opened cart
```

```java
public static void main(String[] args) {
    // handle a request for "asha" that calls checkout()
    // handle a request for "ravi" that calls browse()
}

static void checkout() { audit("opened cart"); audit("paid"); }
static void browse()   { audit("opened cart"); }
```

Use a `ScopedValue`. What happens if you call `audit` directly from `main`, outside any request?
