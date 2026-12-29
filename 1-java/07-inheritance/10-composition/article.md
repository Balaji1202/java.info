# Composition over inheritance

Inheritance is powerful, but it's often overused. A widely followed guideline says: **favor composition over inheritance**. This article explains what that means and why.

## Composition

**Composition** means building a class out of other objects that it holds as fields, and delegating work to them. It models a **has-a** relationship.

```java
public class Engine {
    public void start() { System.out.println("Engine started"); }
}

public class Car {
    private final Engine engine;    // a car HAS an engine

    public Car(Engine engine) {
        this.engine = engine;
    }

    public void drive() {
        engine.start();             // delegate to the engine
        System.out.println("Driving");
    }
}
```

`Car extends Engine` would be nonsense: a car isn't an engine.

## Problems with inheritance

Even when "is-a" sounds right, inheritance can cause trouble:

### Tight coupling

A subclass depends on the details of its parent. If the parent changes how its methods call each other, subclasses can break, even though their own code didn't change. This is called the **fragile base class** problem.

### You inherit everything

Suppose you want a stack and extend `ArrayList`:

```java
public class Stack<T> extends ArrayList<T> {
    public void push(T item) { add(item); }
    public T pop() { return remove(size() - 1); }
}
```

Now your stack also has `add(0, x)`, `remove(3)`, `set`, `sort`… Anyone can break the stack's rules by inserting in the middle. You can't un-inherit them. (Java's old `Stack` class has exactly this flaw.)

With composition, you expose only what makes sense:

```java
public class Stack<T> {
    private final List<T> items = new ArrayList<>();

    public void push(T item) { items.add(item); }
    public T pop() { return items.removeLast(); }
    public boolean isEmpty() { return items.isEmpty(); }
}
```

### One parent only

A class can extend just one class. If you model capabilities through inheritance, you quickly hit combinations you can't express: a `FlyingSwimmingAnimal`? Interfaces plus composition combine freely.

## Composition plus interfaces

The most flexible design combines both: depend on an interface, and receive the implementation through the constructor:

```java
public class ReportService {
    private final Storage storage;      // interface
    private final Notifier notifier;    // interface

    public ReportService(Storage storage, Notifier notifier) {
        this.storage = storage;
        this.notifier = notifier;
    }
}
```

You can mix and match any storage with any notifier, swap them in tests, and add new ones without touching `ReportService`. This is exactly how Spring applications are structured.

## When inheritance is fine

Inheritance is a good fit when:

- the relationship really is "is-a", and will stay that way,
- the parent class was designed to be extended (and documented as such),
- subclasses are variations within one family, like the subclasses of an abstract `Shape`.

It's also common when a framework asks you to extend one of its classes.

## Summary

- Composition: a class holds other objects and delegates to them ("has-a").
- Inheritance couples classes tightly and exposes everything the parent has.
- Prefer composition plus interfaces; use inheritance for genuine, stable "is-a" families.
