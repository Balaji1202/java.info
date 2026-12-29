# Method references

When a lambda does nothing but call an existing method, you can write a **method reference** instead. It's shorter and often reads more clearly.

```java
names.forEach(name -> System.out.println(name));   // lambda
names.forEach(System.out::println);                // method reference
```

The `::` means "use this method as the function".

## The four kinds

### 1. Static method

```java
Function<String, Integer> parse = s -> Integer.parseInt(s);
Function<String, Integer> parse2 = Integer::parseInt;
```

### 2. Method on a particular object

```java
String prefix = "Hello, ";
Function<String, String> greet = prefix::concat;   // prefix.concat(x)
greet.apply("Asha")   // "Hello, Asha"

Consumer<String> print = System.out::println;      // System.out is a specific object
```

### 3. Method on the parameter itself

```java
Function<String, String> upper = s -> s.toUpperCase();
Function<String, String> upper2 = String::toUpperCase;   // call toUpperCase on the argument

Function<Person, String> name = Person::name;            // p -> p.name()
```

This is the form you saw in `Comparator.comparing(Person::name)`.

With two parameters, the first becomes the object and the second the argument:

```java
BiPredicate<String, String> same = String::equalsIgnoreCase;   // (a, b) -> a.equalsIgnoreCase(b)
```

### 4. Constructor

```java
Supplier<ArrayList<String>> make = ArrayList::new;       // () -> new ArrayList<>()
Function<String, Email> toEmail = Email::new;             // s -> new Email(s)
```

## When to use which

Use a method reference when it's clearer than the lambda. `Person::name` is clearer than `p -> p.name()`. But if the reference is confusing, or the lambda does anything extra, stick with the lambda:

```java
people.stream().map(Person::name)                    // clear
people.stream().map(p -> p.name().toUpperCase())     // a lambda is needed here
```

IntelliJ will suggest converting lambdas to method references when it's possible; press Alt+Enter to accept.

## Summary

- `Class::method` or `object::method` refers to an existing method as a function.
- Four kinds: static (`Integer::parseInt`), bound object (`System.out::println`), on the argument (`String::length`), constructor (`ArrayList::new`).
- Use them when they make code clearer.
