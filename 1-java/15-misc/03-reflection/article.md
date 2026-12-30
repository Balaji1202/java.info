deep: true

---

# Reflection

This is a deep dive: it builds on [annotations](info:annotations) and shows the machinery frameworks use to inspect classes at run time. You'll rarely write reflection yourself. You can skip it and continue with [Immutability](info:immutability).

**Reflection** lets a program examine and use classes, methods and fields at run time, by name, without knowing them when the code was written. It's how frameworks like Spring, Hibernate, JUnit and Jackson work their magic.

## Looking at a class

```java
record User(String name, int age) { }

Class<?> type = User.class;               // or someObject.getClass()

type.getSimpleName()                       // "User"
for (var field : type.getDeclaredFields()) {
    System.out.println(field.getName() + ": " + field.getType().getSimpleName());
}
// name: String
// age: int
```

## Calling methods and reading fields

```java
User u = new User("Asha", 30);

var method = User.class.getMethod("name");
Object result = method.invoke(u);           // "Asha"

var field = User.class.getDeclaredField("age");
field.setAccessible(true);                  // allow access to a private field
Object age = field.get(u);                  // 30
```

## Creating objects

```java
Class<?> type = Class.forName("com.example.shop.User");
Object instance = type.getDeclaredConstructor(String.class, int.class).newInstance("Ravi", 25);
```

## Reading annotations

```java
for (var m : SomeController.class.getDeclaredMethods()) {
    if (m.isAnnotationPresent(GetMapping.class)) {
        GetMapping mapping = m.getAnnotation(GetMapping.class);
        System.out.println(m.getName() + " handles " + Arrays.toString(mapping.value()));
    }
}
```

That's essentially what Spring does at startup to find your routes, in much more sophisticated form.

## How frameworks use it

- **JUnit** finds methods annotated with `@Test` and calls them.
- **Jackson** reads an object's fields or accessors to produce JSON, and creates objects from JSON.
- **Hibernate** reads `@Entity` classes and fills their fields from database rows.
- **Spring** creates your `@Service` objects and passes them into constructors.

## Should you use it?

Rarely, in application code. Reflection is slower than normal calls, bypasses compile-time checks (a typo in a method name is only found at run time), and can break encapsulation. It's a tool for building frameworks and libraries. Knowing it exists explains how all those annotations end up doing something.

## Summary

- Reflection inspects and uses classes, methods and fields at run time.
- `Class`, `Method`, `Field` and `Constructor` objects represent parts of a class.
- Frameworks rely on it heavily; application code rarely should.
