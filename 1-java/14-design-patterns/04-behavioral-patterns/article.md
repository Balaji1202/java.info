deep: true

---

# Behavioral patterns: strategy, observer, template method, chain of responsibility

This is a deep dive: it builds on [SOLID](info:solid), [interfaces](info:interfaces) and [lambdas](info:lambdas). You can skip it and continue with [Nested, inner and anonymous classes](info:nested-classes).

Behavioral patterns are about how objects **share responsibilities and communicate**. Modern Java features like lambdas make several of them much lighter than in older books.

## Strategy

A **strategy** is an interchangeable piece of behavior, chosen at run time:

```java
public interface ShippingCost {
    double calculate(Order order);
}

public class Checkout {
    private final ShippingCost shipping;

    public Checkout(ShippingCost shipping) {
        this.shipping = shipping;
    }

    public double total(Order order) {
        return order.subtotal() + shipping.calculate(order);
    }
}

ShippingCost standard = order -> order.weightKg() * 40;
ShippingCost freeOver500 = order -> order.subtotal() >= 500 ? 0 : 60;

new Checkout(freeOver500).total(order);
```

Since `ShippingCost` has one method, a lambda is enough; no class needed. You've used this pattern already: a `Comparator` passed to `sort` is a strategy for ordering.

## Observer

An **observer** registers interest in events, and gets notified when they happen. The publisher doesn't need to know who's listening:

```java
public interface OrderListener {
    void orderPlaced(Order order);
}

public class OrderService {
    private final List<OrderListener> listeners = new ArrayList<>();

    public void addListener(OrderListener l) { listeners.add(l); }

    public void place(Order order) {
        // save the order...
        listeners.forEach(l -> l.orderPlaced(order));
    }
}

orders.addListener(order -> emailService.sendConfirmation(order));
orders.addListener(order -> analytics.track("order_placed", order.id()));
```

Adding a new reaction to orders means adding a listener, not editing `OrderService`. Spring has this built in with application events; see [Application events](info:events). At a larger scale, the same idea across services becomes messaging; see [Messaging with Kafka](info:messaging).

## Template method

A **template method** defines the steps of an algorithm in a base class, and lets subclasses fill in specific steps:

```java
public abstract class DataImport {
    public final ImportResult run(Path file) {   // final: the steps are fixed
        List<String> rows = read(file);
        List<Item> items = rows.stream().map(this::parse).toList();
        validate(items);
        return save(items);
    }

    protected List<String> read(Path file) { ... }        // shared
    protected abstract Item parse(String row);            // each import differs here
    protected void validate(List<Item> items) { }         // optional hook
    protected abstract ImportResult save(List<Item> items);
}
```

It relies on inheritance, so it's less flexible than strategy. Often the same thing can be done by passing the varying steps in as functions. You'll meet it in frameworks, such as Spring's `JdbcTemplate`, which handles connections and errors while you supply the SQL and row mapping.

## Chain of responsibility

A request passes along a **chain of handlers**; each one can handle it, modify it, or pass it on:

```java
public interface Handler {
    void handle(Request request, Chain chain);
}
```

This is exactly how Spring Security's filter chain and servlet filters work (see [The life of a request](info:request-lifecycle)): authentication, CORS, logging and rate limiting each inspect the request and either stop it or let it continue to the next filter, and finally to your controller.

## Patterns and modern Java

Many classic patterns came from languages without lambdas, records or sealed types. In modern Java:

- **Strategy**, **command** and **observer** listeners are often just lambdas.
- **Visitor** (adding operations to a class hierarchy) is often replaced by a [sealed interface with a switch](info:pattern-matching).
- **Iterator** is built into the for-each loop and streams.

Learn the names so you can recognize them, but write the simplest code that does the job.

## Summary

- **Strategy**: swap behavior through an interface, often a lambda.
- **Observer**: notify listeners of events without knowing them in advance.
- **Template method**: a fixed sequence of steps with customizable parts.
- **Chain of responsibility**: handlers in a row, like Spring's filter chain.
- Modern Java makes many patterns smaller; use them where they simplify code.
