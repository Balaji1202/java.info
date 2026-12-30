# Annotations

An **annotation** is a label attached to code that gives extra information to the compiler, tools or frameworks. Annotations start with `@`. You've already used `@Override` and `@Test`.

```java
@Override
public String toString() { ... }
```

Annotations don't change what the code does by themselves. Something has to read them: the compiler, a tool, or a framework at run time.

## Built-in annotations

| Annotation | Meaning |
|---|---|
| `@Override` | this method overrides a parent method; the compiler checks it |
| `@Deprecated` | don't use this anymore; callers get a warning |
| `@SuppressWarnings("unchecked")` | silence a specific compiler warning |
| `@FunctionalInterface` | this interface must have exactly one abstract method |

## Annotations with values

Annotations can take arguments:

```java
@Deprecated(since = "2.0", forRemoval = true)
public void oldMethod() { }

@SuppressWarnings({"unchecked", "rawtypes"})
```

If an annotation has a single element called `value`, you can leave out the name: `@SuppressWarnings("unchecked")`.

## Annotations in frameworks

Annotations are how modern Java frameworks are configured. In Part 2 you'll write code like this:

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping("/{id}")
    public UserResponse get(@PathVariable Long id) { ... }
}

@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue
    private Long id;

    @Column(nullable = false)
    private String email;
}
```

None of these annotations contain logic. Spring and Hibernate scan your classes when the application starts, read the annotations, and act on them: register a URL route, map a class to a database table, and so on. This style is called **declarative**: you say *what* you want, and the framework does the work.

## Defining your own

You can define annotations too, though you'll rarely need to:

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)   // keep it available while the program runs
@Target(ElementType.METHOD)           // can be put on methods
public @interface Timed {
    String value() default "";
}
```

To make it *do* something, code must look for it. Frameworks do this with **reflection**: the ability of a running program to inspect its own classes, methods and fields, including their annotations, and to call methods it didn't know about at compile time. That's how Spring finds every method marked `@GetMapping`. You'll rarely write reflection yourself; the deep dive [Reflection](info:reflection) shows how it works.

## Summary

- Annotations attach metadata to classes, methods, fields and parameters.
- The compiler uses some (`@Override`); frameworks read others at run time (`@Entity`, `@GetMapping`).
- They're the main way to configure Spring and JPA.
