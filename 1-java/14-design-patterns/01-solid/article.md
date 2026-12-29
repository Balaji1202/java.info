# Design principles: SOLID

Code that works is only the start. Code you can **change** safely, months later, is what separates beginners from experienced developers. Some principles help with that. The best known are summed up as **SOLID**. Treat them as guidelines that point out problems, not as laws.

## S: Single responsibility

> A class should have one reason to change.

```java
// Does too much: pricing rules, database access and email formatting
public class OrderService {
    public void placeOrder(Order order) {
        double total = ...;                // pricing logic
        jdbc.update("INSERT ...");         // persistence
        mailer.send("<h1>Thanks!</h1>");   // presentation
    }
}
```

A change to tax rules, the database schema or the email design all touch this one class. Split it so each class has one job: `PriceCalculator`, `OrderRepository`, `OrderConfirmationEmail`, with `OrderService` coordinating them. Each piece becomes easier to understand and test.

## O: Open for extension, closed for modification

> You should be able to add behavior without editing existing, working code.

```java
// Every new payment method means editing this method
double fee(String method, double amount) {
    if (method.equals("card")) return amount * 0.02;
    else if (method.equals("upi")) return 0;
    else if (method.equals("wallet")) return amount * 0.01;
    ...
}
```

With an interface, a new method is a new class:

```java
interface PaymentMethod {
    double fee(double amount);
}

class Card implements PaymentMethod { public double fee(double a) { return a * 0.02; } }
class Upi implements PaymentMethod { public double fee(double a) { return 0; } }
```

That's [polymorphism](info:polymorphism) used deliberately. (When the set of cases is fixed and known, a [sealed interface](info:sealed) with a switch is a fine alternative.)

## L: Liskov substitution

> Anything that works with a parent type must also work with any of its subtypes.

The classic counterexample is a `Square` that extends `Rectangle`. Code that sets a rectangle's width to 5 and height to 2 expects an area of 10, but a square that keeps its sides equal breaks that expectation. If a subclass has to refuse or change the meaning of inherited methods (throwing `UnsupportedOperationException`, ignoring arguments), it probably shouldn't be a subclass. See [Composition over inheritance](info:composition).

## I: Interface segregation

> Don't force classes to depend on methods they don't use.

A huge `UserService` interface with 30 methods means every implementation (and every test fake) must provide all 30. Several small interfaces, such as `UserLookup`, `UserRegistration` and `PasswordReset`, let each client depend on just what it needs.

## D: Dependency inversion

> Depend on abstractions, not on concrete details.

```java
public class ReportService {
    private final PdfExporter exporter = new PdfExporter();   // hard-wired
}
```

```java
public class ReportService {
    private final Exporter exporter;                           // an interface

    public ReportService(Exporter exporter) {                  // supplied from outside
        this.exporter = exporter;
    }
}
```

The second version can export to PDF, CSV or a test fake without changes. This is exactly what Spring's [dependency injection](info:beans-di) is built for.

## Other principles worth knowing

- **DRY (Don't Repeat Yourself)**: one place for each piece of knowledge. But don't merge code that only *looks* alike and changes for different reasons.
- **KISS (Keep It Simple)**: the simplest design that solves today's problem is usually best.
- **YAGNI (You Aren't Gonna Need It)**: don't build flexibility for imagined future needs. An interface with one implementation and no tests that need a fake is often just extra code.
- **Law of Demeter**: talk to your direct collaborators, not to their insides. `order.getCustomer().getAddress().getCity()` couples you to three classes; `order.shippingCity()` couples you to one.

## Balance

Applied blindly, these principles produce dozens of tiny classes and interfaces that are harder to follow than the original. Use them when you feel the pain they address: a class that's hard to test, a change that ripples across many files, a method you're afraid to touch.

## Summary

- **S**ingle responsibility: one reason to change per class.
- **O**pen/closed: extend with new classes rather than editing old ones.
- **L**iskov substitution: subtypes must honor their parent's contract.
- **I**nterface segregation: small, focused interfaces.
- **D**ependency inversion: depend on interfaces, inject implementations.
- Apply them to solve real problems, not by default.
