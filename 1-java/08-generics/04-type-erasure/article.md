# Type erasure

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
if (list instanceof List<String>) { }       // error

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
- You can't use `instanceof List<String>`, `new T()`, or `new T[]`.
- Pass a `Class<T>` when code needs the type at run time.
