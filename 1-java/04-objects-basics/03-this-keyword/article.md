# Methods and "this"

Inside a non-static method, there's always an object that the method was called on. The keyword `this` refers to that object.

## this in methods

```java
public class Counter {
    int count;

    void increment() {
        this.count++;
    }
}

Counter a = new Counter();
Counter b = new Counter();
a.increment();   // inside increment, this is a
a.increment();
b.increment();   // inside increment, this is b

System.out.println(a.count);   // 2
System.out.println(b.count);   // 1
```

There's one `increment` method, shared by all counters. When you call `a.increment()`, Java passes `a` in as `this`, so the method updates `a`'s field.

You don't have to write `this.` when there's no ambiguity. Inside `increment`, plain `count++` means `this.count++`. You need `this` only when a local variable or parameter has the same name as a field, as in constructors:

```java
void setCount(int count) {
    this.count = count;   // field = parameter
}
```

## Returning this: method chaining

A method can return `this`, so calls can be chained:

```java
public class Pizza {
    String size = "medium";
    List<String> toppings = new ArrayList<>();

    Pizza size(String size) {
        this.size = size;
        return this;
    }

    Pizza topping(String topping) {
        toppings.add(topping);
        return this;
    }
}

Pizza order = new Pizza()
        .size("large")
        .topping("cheese")
        .topping("olives");
```

This style is called a **fluent interface**. You'll see it a lot in Java libraries, for example with `StringBuilder` and Spring's configuration APIs.

## Passing this to other methods

An object can hand itself to other code:

```java
public class Player {
    void joinGame(Game game) {
        game.addPlayer(this);
    }
}
```

## Instance methods vs static methods

| | Instance method | Static method |
|---|---|---|
| Declared | `void deposit(...)` | `static void deposit(...)` |
| Called on | an object: `account.deposit(5)` | the class: `Math.max(1, 2)` |
| Has `this`? | yes | no |
| Can use instance fields? | yes | no, there's no object |

The methods you wrote in the fundamentals section were static because there was no object to work on. Once you're modeling things, most methods are instance methods. [Static fields and methods](info:static) covers when static is the right choice.

## Getters and setters

A very common pair of instance methods reads and writes a field:

```java
public class Person {
    private String name;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

They might look pointless, since you could access the field directly. The next-but-one article, [Access modifiers and encapsulation](info:encapsulation), explains why they matter and when you actually need them.

## Summary

- `this` is the object the current method was called on.
- Use `this.field` when a parameter has the same name as a field.
- Returning `this` enables method chaining.
- Instance methods have a `this`; static methods don't.
