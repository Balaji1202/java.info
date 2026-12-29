# Method overriding and super

A subclass can inherit a method as is, or it can **override** it: provide its own version that replaces the parent's.

## Overriding a method

```java
public class Account {
    protected double balance;

    public double monthlyFee() {
        return 50;
    }
}

public class PremiumAccount extends Account {
    @Override
    public double monthlyFee() {
        return 0;   // premium accounts have no fee
    }
}

Account normal = new Account();
Account premium = new PremiumAccount();
normal.monthlyFee()    // 50
premium.monthlyFee()   // 0
```

To override, the method must have the same name, the same parameter types, and a compatible return type.

## Always use @Override

`@Override` is an annotation that tells the compiler: "I intend to override a parent method." If there's no matching method in the parent, because of a typo or wrong parameter type, compilation fails:

```java
@Override
public double monthlyfee() { ... }   // error: method does not override or implement a method from a supertype
```

Without `@Override`, this would silently create a new, unrelated method, and the parent's version would keep being called. It's a cheap safety net, so always use it.

## Calling the parent's version: super

Sometimes you want to extend the parent's behavior rather than replace it. `super.method()` calls the parent's version:

```java
public class StudentAccount extends Account {
    @Override
    public double monthlyFee() {
        return super.monthlyFee() / 2;   // half the normal fee
    }
}
```

## Rules for overriding

- You can't reduce visibility: a `public` method must stay `public` in the subclass.
- A `final` method can't be overridden.
- `static` methods aren't overridden; a static method with the same name in a subclass just hides the parent's.
- `private` methods aren't inherited, so they can't be overridden.

## Overriding vs overloading

They sound alike but are different:

| | Overloading | Overriding |
|---|---|---|
| Where | same class (or subclass) | subclass |
| Parameters | different | same |
| Chosen | at compile time, by argument types | at run time, by the object's actual class |

## Overriding toString

The most common override of all is `toString`, which every class inherits from `Object`. It's used whenever an object is printed or joined with a string:

```java
public class Account {
    private final String owner;
    private double balance;

    @Override
    public String toString() {
        return "Account[owner=" + owner + ", balance=" + balance + "]";
    }
}

System.out.println(account);   // Account[owner=Asha, balance=150.0]
```

Without it, you'd see something like `Account@1b6d3586`. A good `toString` makes debugging and logging much easier. (Records generate one for you.)

## Summary

- Overriding replaces an inherited method with the subclass's own version.
- Always mark overrides with `@Override`.
- `super.method()` calls the parent's version.
- Override `toString` to make objects print readably.
