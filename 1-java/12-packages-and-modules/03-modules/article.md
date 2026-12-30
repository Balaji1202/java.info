deep: true

---

# The module system

This is a deep dive: it builds on [packages](info:packages) and [the classpath](info:classpath-jars). Most applications, including Spring Boot ones, never declare modules. You can skip it and continue with [Algorithmic complexity](info:complexity).

Java 9 introduced the **Java Platform Module System** (JPMS). A module is a named group of packages that declares which packages it **exports** to other modules and which modules it **requires**.

## A module declaration

A module is defined by a `module-info.java` file at the root of its source folder:

```java
module com.example.shop {
    requires java.sql;
    requires com.fasterxml.jackson.databind;

    exports com.example.shop.api;
}
```

- `requires` lists the modules this one depends on.
- `exports` lists the packages other modules may use. Everything else is hidden, **even `public` classes**.

That last point is the main benefit: strong encapsulation at the package level. A library can keep its internal packages truly internal.

## The JDK itself is modular

The JDK is split into about 70 modules: `java.base` (core classes, always available), `java.sql`, `java.net.http`, `java.desktop` and more. You can list them:

```bash
java --list-modules
```

This allows building a minimal runtime containing only the modules an application needs, with the `jlink` tool, which is useful for small container images.

## Do you need to use modules?

For most application code, **no**. If there's no `module-info.java`, your code runs on the classpath as before. Spring Boot applications typically don't use `module-info.java`, and many libraries don't either.

You'll mostly encounter modules:

- in error messages like `module X does not export package Y to module Z`, when a library uses JDK internals that are no longer accessible,
- when building libraries that want strong encapsulation,
- when using `jlink` to make small runtimes.

## Module imports (Java 25)

Java 25 added `import module`, which imports every exported package of a module at once:

```java
import module java.base;   // java.util, java.io, java.time, java.util.stream, ...
```

This is mainly a convenience for small programs and learning. Compact source files (see [Hello, world!](info:hello-world)) import `java.base` automatically.

## Summary

- A module groups packages and declares what it `requires` and `exports`.
- Non-exported packages are hidden from other modules, even their public classes.
- The JDK is modular; `jlink` builds trimmed runtimes.
- Most applications, including typical Spring Boot apps, don't need their own `module-info.java`.
