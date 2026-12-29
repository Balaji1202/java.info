# Constructors

In the previous article we created an object and then set its fields one at a time. That's tedious, and it's easy to forget a field. A **constructor** sets up an object at the moment it's created.

## Writing a constructor

A constructor looks like a method, but it has the **same name as the class** and **no return type**:

```java
public class BankAccount {
    String owner;
    double balance;

    BankAccount(String owner, double initialBalance) {
        this.owner = owner;
        this.balance = initialBalance;
    }
}
```

Now creating an account requires these values:

```java
BankAccount account = new BankAccount("Asha", 500);
```

The arguments after `new BankAccount` are passed to the constructor, which runs before you get the object back.

## this

Inside the constructor, the parameter `owner` has the same name as the field `owner`. The parameter "wins": plain `owner` means the parameter. `this.owner` means "the `owner` field of the object being created". So `this.owner = owner;` copies the parameter into the field.

You could use different parameter names to avoid `this`, but matching names plus `this` is the standard Java style. More on `this` in the [next article](info:this-keyword).

## The default constructor

If you don't write any constructor, Java provides an invisible one with no parameters. That's why `new BankAccount()` worked before.

As soon as you write *any* constructor, the invisible one disappears:

```java
new BankAccount("Asha", 500);   // OK
new BankAccount();              // error: no such constructor
```

That's usually what you want: it forces everyone to provide the required data.

## Multiple constructors

Like methods, constructors can be overloaded:

```java
public class BankAccount {
    String owner;
    double balance;

    BankAccount(String owner, double initialBalance) {
        this.owner = owner;
        this.balance = initialBalance;
    }

    BankAccount(String owner) {
        this(owner, 0);   // call the other constructor
    }
}
```

`this(...)` calls another constructor of the same class. It avoids repeating the setup logic. Up to Java 24 it had to be the very first statement in the constructor. Since Java 25 you may put statements before it, for example to check an argument, as long as they don't use the object being created.

```java
new BankAccount("Asha", 500);   // balance 500
new BankAccount("Ravi");        // balance 0
```

## Validating in the constructor

A constructor is the perfect place to reject invalid data, so an invalid object can never exist:

```java
BankAccount(String owner, double initialBalance) {
    if (owner == null || owner.isBlank()) {
        throw new IllegalArgumentException("owner is required");
    }
    if (initialBalance < 0) {
        throw new IllegalArgumentException("initial balance can't be negative");
    }
    this.owner = owner;
    this.balance = initialBalance;
}
```

`throw` stops the constructor with an error, so no object is created. You'll learn about this in [Exceptions](info:exceptions).

## Final fields

Fields that should never change after construction can be `final`. Java then requires that the constructor assigns them exactly once:

```java
public class BankAccount {
    final String accountNumber;
    double balance;

    BankAccount(String accountNumber) {
        this.accountNumber = accountNumber;
    }
}
```

Making fields `final` whenever possible is a good habit. It makes objects easier to reason about.

## Field initializers

A field can also get its starting value where it's declared:

```java
public class Cart {
    List<String> items = new ArrayList<>();
    int maxItems = 50;
}
```

These run before the constructor body. They're handy for values that don't depend on constructor arguments.

## Summary

- A constructor has the class's name and no return type; it runs when you call `new`.
- `this.field = parameter` copies parameters into fields.
- Java provides a no-argument constructor only if you write none.
- `this(...)` calls another constructor; use it to avoid duplication.
- Validate input in the constructor so invalid objects can't exist.
