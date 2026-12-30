deep: true

---

# Type erasure

This is a deep dive: it builds on [Generics, the basics](info:generics) and explains what happens to type arguments at run time. You can skip it and continue with [Exceptions: try, catch, finally](info:exceptions).

Generics are checked by the compiler, but at run time, the type arguments are gone. This is called **type erasure**. It explains some odd limitations you'll eventually bump into.

## What erasure means

When Java compiles generic code, it checks all the types, then removes the type arguments from the bytecode. A `List<String>` and a `List<Integer>` are both just `List` when the program runs:

```java
List<String> a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass());   // true
```

Java did it this way in 2004 so that generic code could work with all the existing, pre-generics libraries.

## Consequences

Because the type argument doesn't exist at run time, some things are impossible:

```java
// Can't check the type argument
Object value = loadSomething();
if (value instanceof List<String>) { }      // error: Object cannot be safely cast to List<String>

// Can't create an instance of T
public <T> T create() {
    return new T();                          // error
}

// Can't create a generic array
T[] array = new T[10];                       // error

// Can't overload on type argument alone
void process(List<String> list) { }
void process(List<Integer> list) { }         // error: same erasure
```

You can check the raw type with a wildcard, `value instanceof List<?>`, because that doesn't claim anything about the elements. (The compiler does accept `instanceof List<String>` when it can already prove the type from the variable's declared type, for example `Collection<String> c; c instanceof List<String>`, because no run-time check of the element type is needed.)

## Workarounds

When you need the type at run time, pass a `Class` object explicitly:

```java
public static <T> T create(Class<T> type) throws Exception {
    return type.getDeclaredConstructor().newInstance();
}

User u = create(User.class);
```

You'll see this pattern in libraries. For example, JSON libraries ask for the target class: `objectMapper.readValue(json, User.class)`. For generic targets like `List<User>`, they use a special "type reference" trick to capture the full type.

## Does this matter day to day?

Rarely. The compiler catches type errors before erasure happens, so your code is just as safe. You'll mostly notice erasure when an error message says something like "both methods have the same erasure", or when a library asks you for a `Class<T>` argument. Now you know why.

## Summary

- Generic type arguments are checked at compile time and erased at run time.
- You can't use `new T()` or `new T[]`, and you can't check `obj instanceof List<String>` on an arbitrary object; use `List<?>` instead.
- Pass a `Class<T>` when code needs the type at run time.
