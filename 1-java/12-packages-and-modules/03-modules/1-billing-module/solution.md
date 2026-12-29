1. The declaration:

```java
module com.example.billing {
    requires java.net.http;

    exports com.example.billing.api;
}
```

`java.net.http` must be required because `HttpClient` lives there. `java.base` (with `java.lang`, `java.util` and so on) is always available, so it's never listed. Only the `api` package is exported.

2. Compilation fails, even if `TaxTable` is a `public` class:

```
error: package com.example.billing.internal is not visible
  (package com.example.billing.internal is declared in module com.example.billing, which does not export it)
```

This is the strong encapsulation modules add: a package that isn't exported is hidden from other modules, whatever the access modifiers inside it say.
