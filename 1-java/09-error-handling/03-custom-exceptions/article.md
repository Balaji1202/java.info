# Custom exceptions

Built-in exceptions like `IllegalArgumentException` cover general problems. For errors specific to your application, such as "insufficient funds" or "user not found", create your own exception classes.

## Creating one

```java
public class InsufficientFundsException extends RuntimeException {
    private final double requested;
    private final double available;

    public InsufficientFundsException(double requested, double available) {
        super("Requested " + requested + " but only " + available + " available");
        this.requested = requested;
        this.available = available;
    }

    public double getRequested() { return requested; }
    public double getAvailable() { return available; }
}
```

- Extend `RuntimeException` for an unchecked exception (the usual choice) or `Exception` for a checked one.
- Pass a message to `super(...)`; that's what `getMessage()` returns.
- Add fields for details that handlers might need.

Using it:

```java
public void withdraw(double amount) {
    if (amount > balance) {
        throw new InsufficientFundsException(amount, balance);
    }
    balance -= amount;
}

try {
    account.withdraw(5000);
} catch (InsufficientFundsException e) {
    System.out.println("You can withdraw at most " + e.getAvailable());
}
```

## Supporting a cause

If your exception may wrap another one, add a constructor that accepts a cause:

```java
public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}

try {
    gateway.charge(card, amount);
} catch (IOException e) {
    throw new PaymentFailedException("Could not reach payment gateway", e);
}
```

## Why custom exceptions?

- **Callers can catch exactly what they care about.** `catch (InsufficientFundsException e)` is precise; `catch (RuntimeException e)` catches everything.
- **They carry structured information**, like the amounts above, rather than just text.
- **They describe the domain.** `UserNotFoundException` explains itself in logs.
- **Web frameworks can map them to responses.** In Spring, a `UserNotFoundException` can automatically become an HTTP 404. See [Error handling in APIs](info:error-handling-api).

## Don't overdo it

You don't need a new class for every possible failure. A handful of meaningful types, perhaps with a shared parent, is enough:

```java
public class DomainException extends RuntimeException { ... }
public class NotFoundException extends DomainException { ... }
public class ConflictException extends DomainException { ... }
```

## Summary

- Create exceptions by extending `RuntimeException` (unchecked) or `Exception` (checked).
- Pass a helpful message to `super`, and add fields for useful details.
- Provide a constructor that accepts a cause when wrapping other exceptions.
- Use a small number of meaningful exception types.
