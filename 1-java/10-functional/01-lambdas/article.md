# Lambda expressions

Sometimes you want to pass **behavior** to a method, not just data: "sort these by price", "keep only the active users", "run this when the button is clicked". A **lambda expression** is a short way to write a piece of behavior as a value.

## From class to lambda

Suppose we want to sort names by length. `list.sort` needs a `Comparator`, an object with a `compare` method. Without lambdas, you'd write a class:

```java
class ByLength implements Comparator<String> {
    @Override
    public int compare(String a, String b) {
        return Integer.compare(a.length(), b.length());
    }
}

names.sort(new ByLength());
```

With a lambda, the same thing is one line:

```java
names.sort((a, b) -> Integer.compare(a.length(), b.length()));
```

The lambda `(a, b) -> Integer.compare(a.length(), b.length())` *is* the `compare` method, written inline. Java figures out the rest.

## Syntax

```java
(parameters) -> expression
(parameters) -> { statements; }
```

Variations:

```java
() -> System.out.println("hi")                // no parameters
x -> x * 2                                    // one parameter: parentheses optional
(a, b) -> a + b                               // two parameters
(String s) -> s.length()                      // explicit types (rarely needed)
(a, b) -> {                                   // block body: use return
    int sum = a + b;
    return sum * 2;
}
```

Parameter types are almost always inferred from context.

## Where can lambdas go?

A lambda can be used wherever Java expects a **functional interface**: an interface with exactly one abstract method. `Comparator`, `Runnable` and the interfaces in `java.util.function` are all functional interfaces. The lambda provides the implementation of that one method.

```java
Runnable task = () -> System.out.println("running");
task.run();

Comparator<String> byLength = (a, b) -> Integer.compare(a.length(), b.length());
```

The [next article](info:functional-interfaces) lists the common ones.

## Lambdas you've already seen

```java
list.removeIf(n -> n < 0);
list.forEach(item -> System.out.println(item));
map.computeIfAbsent(key, k -> new ArrayList<>());
map.forEach((k, v) -> System.out.println(k + "=" + v));
```

## Capturing variables

A lambda can use variables from the surrounding code:

```java
int minimum = 18;
List<Person> adults = new ArrayList<>(people);
adults.removeIf(p -> p.age() < minimum);
```

But those local variables must be **effectively final**: never reassigned after their first assignment.

```java
int count = 0;
names.forEach(n -> count++);   // error: local variables referenced from a lambda expression must be final or effectively final
```

This restriction prevents confusing bugs, especially when lambdas run on other threads. For counting and summing, use streams instead (see [Streams, introduction](info:streams)).

## Keep lambdas short

Lambdas are great for one or two lines. If a lambda grows long, move the logic into a named method and refer to it, which reads better and can be tested on its own:

```java
orders.removeIf(order -> isExpired(order));
// or, with a method reference:
orders.removeIf(this::isExpired);
```

## Summary

- A lambda is a short way to write behavior as a value: `(a, b) -> a + b`.
- It implements the single abstract method of a functional interface.
- Lambdas can use local variables only if they're effectively final.
- Keep them short; extract longer logic into methods.
