# Interfaces

An **interface** describes what a class can do, without saying how. It's a contract: any class that implements the interface promises to provide its methods. Interfaces are everywhere in Java, and they're at the heart of how Spring applications are built.

## Declaring and implementing

```java
public interface Notifier {
    void send(String to, String message);
}

public class EmailNotifier implements Notifier {
    @Override
    public void send(String to, String message) {
        System.out.println("Emailing " + to + ": " + message);
    }
}

public class SmsNotifier implements Notifier {
    @Override
    public void send(String to, String message) {
        System.out.println("Texting " + to + ": " + message);
    }
}
```

- Interface methods are `public` and abstract by default, so you don't write those words.
- `implements Notifier` promises that the class provides every method of `Notifier`.

## Programming to an interface

Code that needs to notify someone depends only on the interface:

```java
public class OrderService {
    private final Notifier notifier;

    public OrderService(Notifier notifier) {
        this.notifier = notifier;
    }

    public void placeOrder(String customer) {
        // ... save the order ...
        notifier.send(customer, "Thanks for your order!");
    }
}

new OrderService(new EmailNotifier()).placeOrder("asha@x.in");
new OrderService(new SmsNotifier()).placeOrder("+91 98765 43210");
```

`OrderService` doesn't know or care how notifications are sent. You can:

- switch from email to SMS without touching `OrderService`,
- pass a fake `Notifier` in tests that just records what was sent,
- add a `WhatsAppNotifier` later.

Passing dependencies in through the constructor like this is called **dependency injection**. Spring Boot automates it, as you'll see in [Beans and dependency injection](info:beans-di).

## Implementing multiple interfaces

A class extends only one class but can implement any number of interfaces:

```java
public class Document implements Printable, Comparable<Document>, AutoCloseable {
    ...
}
```

Each interface adds a capability: it can be printed, compared, and closed.

## Interfaces as types

An interface is a type, just like a class. You can declare variables, parameters, return types and collection elements with it:

```java
Notifier n = new EmailNotifier();
List<Notifier> channels = List.of(new EmailNotifier(), new SmsNotifier());
for (Notifier channel : channels) {
    channel.send("asha", "Server is down");   // polymorphism
}
```

You've used this already: `List` is an interface, and `ArrayList` implements it.

## Constants in interfaces

Fields in an interface are automatically `public static final`, so they're constants:

```java
public interface Limits {
    int MAX_UPLOAD_MB = 25;
}
```

This works, but many developers prefer putting constants in a class or enum instead.

## Interfaces from the standard library

You'll meet these constantly:

| Interface | Meaning |
|---|---|
| `List`, `Set`, `Map` | collections |
| `Comparable<T>` | has a natural order |
| `Comparator<T>` | compares two objects |
| `Runnable` | a task with no result |
| `AutoCloseable` | can be closed with try-with-resources |
| `Iterable<T>` | can be used in a for-each loop |
| `Function`, `Predicate`, `Supplier`… | functional interfaces for lambdas |

## Summary

- An interface declares methods that implementing classes must provide.
- `class X implements A, B` can implement many interfaces.
- Depend on interfaces, not concrete classes, so implementations can be swapped and faked.
- Interfaces can be used as types anywhere a class can.
