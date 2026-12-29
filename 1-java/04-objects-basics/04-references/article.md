# Object references, copying and null

This article covers how Java stores objects. Understanding it explains a lot of behavior that otherwise seems mysterious, and it's how you avoid one of Java's most common errors.

## Variables hold references, not objects

A primitive variable holds its value directly:

```java
int a = 5;
int b = a;   // b gets a copy of 5
b = 10;
System.out.println(a);   // 5: unaffected
```

An object variable holds a **reference**: think of it as the object's address in memory. The object itself lives somewhere else (on the *heap*).

```java
BankAccount x = new BankAccount("Asha", 100);
BankAccount y = x;   // copies the reference, not the object!

y.deposit(50);
System.out.println(x.balance);   // 150.0
```

There's only **one** account object. `x` and `y` are two names pointing at it, like two people with the same house address. Changes through one are visible through the other.

```
x ──┐
    ├──▶ [ BankAccount: Asha, 150.0 ]
y ──┘
```

## Comparing references: == vs equals

Now the rule from [Comparisons](info:comparison) makes sense:

- `==` asks: "do these two variables point to the **same** object?"
- `equals` asks: "are these two objects **equivalent** in content?" (if the class defines what that means)

```java
BankAccount a = new BankAccount("Asha", 100);
BankAccount b = new BankAccount("Asha", 100);
BankAccount c = a;

a == b   // false: two different objects
a == c   // true: the same object
```

For `String`, `equals` compares the text. For your own classes, `equals` compares references unless you define it yourself. See [equals and hashCode](info:equals-hashcode), and [Records](info:records) for a shortcut.

## Passing objects to methods

Java always passes arguments **by value**: a method gets a copy of what's in the variable. For an object variable, what's in it is a reference. So the method gets a copy of the reference and can modify the same object:

```java
static void addBonus(BankAccount account) {
    account.deposit(100);       // changes the caller's object
}

static void replace(BankAccount account) {
    account = new BankAccount("Someone else", 0);   // only changes the local copy
}

BankAccount acc = new BankAccount("Asha", 0);
addBonus(acc);
replace(acc);
System.out.println(acc.owner + " " + acc.balance);   // Asha 100.0
```

`addBonus` follows the reference and changes the object. `replace` just points its own copy of the reference somewhere else, which the caller never sees.

## Copying an object

Since `=` only copies the reference, how do you get a real, independent copy? You create a new object with the same data. A common approach is a **copy constructor**:

```java
public class Point {
    int x, y;

    Point(int x, int y) { this.x = x; this.y = y; }

    Point(Point other) {          // copy constructor
        this(other.x, other.y);
    }
}

Point p1 = new Point(1, 2);
Point p2 = new Point(p1);   // independent copy
p2.x = 99;
System.out.println(p1.x);   // 1
```

Watch out for fields that are themselves objects (like a list). Copying the field copies the reference, so both objects share that list. A **deep copy** creates new copies of those inner objects too. The cleanest way to avoid all this is to make objects that can't change in the first place. See [Immutability](info:immutability).

## null

A reference variable can also point to nothing at all. That's `null`:

```java
BankAccount account = null;
```

`null` means "no object". You can check for it:

```java
if (account != null) {
    account.deposit(10);
}
```

But if you call a method or access a field through `null`, there's no object to work on, and the program crashes:

```java
BankAccount account = null;
account.deposit(10);
// Exception in thread "main" java.lang.NullPointerException:
//   Cannot invoke "BankAccount.deposit(double)" because "account" is null
```

This is the infamous **NullPointerException** (NPE). Modern Java gives helpful messages that say exactly what was null. (If you compile with plain `javac`, the message shows `"<local1>"` instead of the variable name. IDEs and build tools like Maven and Gradle compile with the `-g` option, which keeps the names.)

### Avoiding NullPointerExceptions

- **Initialize fields** in the constructor so they're never left `null`.
- **Return empty collections** instead of `null` from methods that return lists.
- **Check parameters** early: `Objects.requireNonNull(owner, "owner")` throws a clear error immediately, instead of a confusing one later.
- **Use `Optional`** to make "might not have a value" explicit in return types. See [Optional](info:optional).

## Summary

- Object variables hold references. Assigning one variable to another shares the same object.
- `==` checks whether two references point to the same object; `equals` compares contents.
- Methods receive copies of references, so they can modify the caller's objects but not replace them.
- `null` means "no object". Using it causes a `NullPointerException`.
