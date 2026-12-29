# Classes and objects

So far we've worked with simple values: numbers, text, booleans. Real programs deal with *things*: customers, orders, products, bank accounts. Each thing has data (a customer has a name and an email) and behavior (an account can be deposited into). Java models such things with **classes** and **objects**.

## Class versus object

- A **class** is a blueprint. It describes what data a kind of thing has and what it can do.
- An **object** is one concrete thing built from that blueprint. It's also called an **instance** of the class.

One `Car` class can produce many car objects, each with its own color and mileage.

## Defining a class

```java
public class BankAccount {
    String owner;
    double balance;

    void deposit(double amount) {
        balance += amount;
    }

    void printBalance() {
        System.out.println(owner + " has " + balance);
    }
}
```

This class has:

- two **fields** (`owner`, `balance`): variables that each object gets its own copy of,
- two **methods** (`deposit`, `printBalance`): actions that work on the object's fields.

Notice these methods are **not** `static`. They belong to an individual object and use that object's fields.

## Creating objects with new

```java
BankAccount account = new BankAccount();
account.owner = "Asha";
account.deposit(500);
account.deposit(250);
account.printBalance();   // Asha has 750.0
```

- `new BankAccount()` creates a new object in memory.
- The variable `account` holds a **reference** to it, a way to reach it.
- The **dot** (`.`) accesses a field or calls a method on that object.

Each object has its own fields:

```java
BankAccount a = new BankAccount();
a.owner = "Asha";
a.deposit(100);

BankAccount b = new BankAccount();
b.owner = "Ravi";
b.deposit(900);

a.printBalance();   // Asha has 100.0
b.printBalance();   // Ravi has 900.0
```

`deposit` changed `a`'s balance in the first call and `b`'s in the second. A non-static method always works on the object it's called on.

## Default field values

Fields that you don't set get a default value: `0` for numbers, `false` for booleans, and `null` for objects. (This differs from local variables inside methods, which must be assigned before use.) In the example above, `balance` started at `0.0`.

Relying on defaults is fragile. It's better to require important values when the object is created, which is what [constructors](info:constructors) are for.

## Where does the class go?

Each public class goes in its own file named after it: `BankAccount.java`. Put `BankAccount.java` next to `Main.java`, and `Main` can use `BankAccount` directly.

That works because neither file starts with a `package` line, so both classes are in the same (unnamed) package. In bigger projects, every file starts with a `package` declaration, and classes in the same package can use each other without any extra code. Classes in other packages need an `import`. See [Packages and imports](info:packages).

## You've already used objects

`String` is a class, and every piece of text is a `String` object:

```java
import java.util.Scanner;    // Scanner lives in the java.util package

String name = "Asha";        // a String object
int len = name.length();     // calling a method on it
Scanner in = new Scanner(System.in);   // creating an object with new
```

The standard library contains thousands of classes. Learning Java is largely about learning to design your own classes and use existing ones.

## Why organize code this way?

Grouping data with the code that works on it has big advantages:

- **It models the problem.** A shop program has `Product`, `Cart` and `Order` classes, which mirror how people think about a shop.
- **It keeps related things together.** Everything about accounts is in `BankAccount`.
- **It protects data.** As you'll see in [Access modifiers and encapsulation](info:encapsulation), a class can control how its fields are changed. For example, `BankAccount` can refuse a withdrawal that's larger than the balance. Our simple version above doesn't do that yet: any code can still write `account.balance = -500;`.

## Summary

- A class is a blueprint; an object is an instance created from it with `new`.
- Fields hold each object's data; methods define its behavior.
- Use the dot to access fields and call methods: `account.deposit(100)`.
- Each object has its own copy of the fields.
