# Generics, the basics

You've been using generics since the collections section: `List<String>`, `Map<String, Integer>`. **Generics** let a class or method work with many types while keeping full type safety. This article shows how to write your own.

## The problem generics solve

Imagine a box that can hold one item. Without generics, you'd write it with `Object`:

```java
public class Box {
    private Object item;
    public void put(Object item) { this.item = item; }
    public Object get() { return item; }
}

Box box = new Box();
box.put("hello");
String s = (String) box.get();   // cast needed
Integer n = (Integer) box.get(); // compiles, but crashes at run time: ClassCastException
```

The compiler can't help you: it doesn't know what's in the box.

## A generic class

```java
public class Box<T> {
    private T item;

    public void put(T item) { this.item = item; }
    public T get() { return item; }
}
```

`T` is a **type parameter**: a placeholder for a real type that's chosen when the box is used.

```java
Box<String> words = new Box<>();
words.put("hello");
String s = words.get();       // no cast
words.put(42);                // compile error: 42 is not a String

Box<Integer> numbers = new Box<>();
numbers.put(42);
int n = numbers.get();
```

One class, many uses, all checked by the compiler.

## Naming type parameters

By convention, type parameters are single capital letters:

| Letter | Usually means |
|---|---|
| `T` | type |
| `E` | element (in collections) |
| `K`, `V` | key, value (in maps) |
| `R` | result |

## Multiple type parameters

```java
public record Pair<A, B>(A first, B second) { }

Pair<String, Integer> p = new Pair<>("age", 30);
String key = p.first();
Integer value = p.second();
```

## Generic interfaces

Interfaces can be generic too. Many standard ones are:

```java
public interface Repository<T, ID> {
    T findById(ID id);
    List<T> findAll();
    void save(T item);
}

public class UserRepository implements Repository<User, Long> {
    public User findById(Long id) { ... }
    public List<User> findAll() { ... }
    public void save(User user) { ... }
}
```

This is exactly the shape of Spring Data's `JpaRepository<User, Long>`, which you'll use in [Repositories and query methods](info:repositories).

## The diamond

On the right side of `new`, you can leave the angle brackets empty, and Java infers the type from the left:

```java
Map<String, List<Integer>> scores = new HashMap<>();
```

## Primitives aren't allowed

Type arguments must be reference types: `Box<int>` doesn't compile. Use the wrapper: `Box<Integer>`. Autoboxing handles the conversions.

## Summary

- Generics let classes and interfaces work with any type, checked at compile time.
- Declare type parameters in angle brackets: `class Box<T>`.
- Choose the type when you use it: `Box<String>`. Use `<>` on the right to let Java infer it.
- Type arguments must be reference types, not primitives.
