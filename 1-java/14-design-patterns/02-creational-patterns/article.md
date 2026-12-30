deep: true

---

# Creational patterns: factory, builder, singleton

This is a deep dive: it builds on [SOLID](info:solid) and the objects and inheritance chapters. You'll recognize builders and factories from the standard library without it. You can skip it and continue with [Nested, inner and anonymous classes](info:nested-classes).

A **design pattern** is a named, reusable solution to a common design problem. Knowing the names helps you recognize them in libraries and frameworks, and talk about designs with other developers. This article covers patterns about **creating objects**.

## Static factory method

A static method that creates instances, used instead of (or alongside) a public constructor:

```java
public final class Money {
    private final long paise;

    private Money(long paise) { this.paise = paise; }

    public static Money ofRupees(double rupees) { return new Money(Math.round(rupees * 100)); }
    public static Money zero() { return new Money(0); }
}
```

Compared with constructors, factory methods have descriptive names, can return cached instances, and can return a subtype. You use them all the time: `List.of`, `Optional.empty`, `LocalDate.of`, `Integer.valueOf`. See [Static fields and methods](info:static).

## Factory

A **factory** decides *which* class to create, so callers don't need to know:

```java
public interface Notifier {
    void send(String to, String message);
}

public final class Notifiers {
    public static Notifier forChannel(String channel) {
        return switch (channel) {
            case "email" -> new EmailNotifier();
            case "sms" -> new SmsNotifier();
            case "push" -> new PushNotifier();
            default -> throw new IllegalArgumentException("Unknown channel: " + channel);
        };
    }
}

Notifier n = Notifiers.forChannel(user.preferredChannel());
```

Callers depend only on the `Notifier` interface. Adding a channel changes the factory, not every caller. In Spring, you often don't need a hand-written factory: inject a `Map<String, Notifier>` and Spring fills it with every `Notifier` bean, keyed by bean name.

## Builder

When an object has many fields, especially optional ones, constructors become unreadable:

```java
new HttpRequest("https://api.example.com", "POST", body, headers, 5000, 3, true, null);
// which argument is which?
```

A **builder** sets fields by name, step by step, and creates the object at the end:

```java
public final class EmailMessage {
    private final String to;
    private final String subject;
    private final String body;
    private final List<String> cc;
    private final boolean highPriority;

    private EmailMessage(Builder b) {
        this.to = Objects.requireNonNull(b.to, "to");
        this.subject = b.subject;
        this.body = b.body;
        this.cc = List.copyOf(b.cc);
        this.highPriority = b.highPriority;
    }

    public static Builder builder() { return new Builder(); }

    public static final class Builder {
        private String to;
        private String subject = "";
        private String body = "";
        private final List<String> cc = new ArrayList<>();
        private boolean highPriority;

        public Builder to(String to) { this.to = to; return this; }
        public Builder subject(String s) { this.subject = s; return this; }
        public Builder body(String b) { this.body = b; return this; }
        public Builder cc(String address) { this.cc.add(address); return this; }
        public Builder highPriority() { this.highPriority = true; return this; }

        public EmailMessage build() { return new EmailMessage(this); }
    }
}

EmailMessage msg = EmailMessage.builder()
        .to("asha@example.com")
        .subject("Your order shipped")
        .cc("support@example.com")
        .highPriority()
        .build();
```

Readable, with optional parts and validation in one place, and the final object is immutable. You'll see builders everywhere: `HttpClient.newBuilder()`, `RestClient.builder()`, `Thread.ofVirtual()`. Lombok's `@Builder` generates one for you (see [Lombok](info:lombok)).

For a few fields, a [record](info:records) with a constructor or a couple of static factories is simpler.

## Singleton

A **singleton** is a class with exactly one instance in the application. Older code often uses a private constructor and a `static final` field; the simplest modern implementation is an enum:

```java
public enum AppClock {
    INSTANCE;

    public Instant now() { return Instant.now(); }
}
```

An enum with a single value is the simplest correct way: thread-safe and impossible to duplicate.

But hand-written singletons are global state: any code can reach them, and tests can't swap them for fakes. In Spring applications, **every bean is already a singleton** managed by the container, and you get it through injection rather than a global `INSTANCE`. So in practice you rarely write this pattern yourself; you write a `@Service` and let Spring create one.

## Summary

- **Static factory methods** give named, flexible alternatives to constructors.
- **Factories** choose which implementation to create, so callers depend on an interface.
- **Builders** construct objects with many optional fields readably, ending with an immutable object.
- **Singletons** ensure one instance; in Spring, beans already are singletons, so prefer injection over global instances.
