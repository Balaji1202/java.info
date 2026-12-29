# Access modifiers and encapsulation

So far, any code could change any field directly:

```java
account.balance = -1_000_000;   // nothing stops this
```

That's dangerous. A bank account should never be changed except through deposits and withdrawals that follow the rules. **Encapsulation** means hiding an object's internal data and exposing only safe operations.

## Access modifiers

Java controls who can see a field, method or class with **access modifiers**:

| Modifier | Visible to |
|---|---|
| `private` | only code inside the same class |
| *(none)* "package-private" | code in the same package |
| `protected` | the same package, plus subclasses (see [Inheritance](info:inheritance)) |
| `public` | everyone |

## Making fields private

```java
public class BankAccount {
    private final String owner;
    private double balance;

    public BankAccount(String owner, double initialBalance) {
        if (initialBalance < 0) {
            throw new IllegalArgumentException("initial balance can't be negative");
        }
        this.owner = owner;
        this.balance = initialBalance;
    }

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("deposit must be positive");
        }
        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("withdrawal must be positive");
        }
        if (amount > balance) {
            throw new IllegalStateException("insufficient funds");
        }
        balance -= amount;
    }

    public double getBalance() {
        return balance;
    }

    public String getOwner() {
        return owner;
    }
}
```

Now:

```java
BankAccount acc = new BankAccount("Asha", 100);
acc.deposit(50);
System.out.println(acc.getBalance());   // 150.0
acc.balance = -1;                       // compile error: balance has private access
```

The only way to change the balance is through `deposit` and `withdraw`, which enforce the rules. The balance can never become negative, no matter what other code does.

## Getters and setters

A method that returns a private field is a **getter** (`getBalance`). One that sets a field is a **setter**. If `BankAccount` had a non-final `email` field, its setter would look like this:

```java
public void setEmail(String email) {
    this.email = email;
}
```

(`owner` can't have a setter, because it's `final`.)

Boolean getters are usually named `isX`: `isActive()`, `isEmpty()`.

Don't add setters automatically for every field. Ask whether the field *should* change from outside. `BankAccount` has no `setBalance`, on purpose: changes go through `deposit` and `withdraw`. Fewer ways to change an object means fewer ways to break it.

## Why bother with getters at all?

Why not just make fields public? Because a method gives you control later:

- You can add validation to a setter without changing any code that calls it.
- You can change how data is stored internally (say, storing the balance in paise as a `long`) while `getBalance()` keeps returning the same thing.
- You can make a field read-only by providing only a getter.

## A rule of thumb

- Make **fields `private`**, always.
- Make **methods `public`** only if other classes need them; keep helpers `private`.
- Make classes `public` if other packages need them.

Start with the most restrictive access and loosen it only when you need to. It's easy to make something more visible later, and hard to take visibility away once other code depends on it.

## Summary

- Encapsulation: keep data private and expose only safe operations.
- `private` (class only), package-private (no modifier), `protected`, `public`.
- Make fields private; provide getters and only the setters that make sense.
- Methods are where you enforce rules, so invalid states can't happen.
