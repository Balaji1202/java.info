# Inheritance

Classes often share a lot. In a school system, students and teachers both have a name, an email and a phone number. **Inheritance** lets one class build on another, reusing its fields and methods and adding its own.

## extends

```java
public class Person {
    protected final String name;
    protected final String email;

    public Person(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public String getName() { return name; }

    public String contactLine() {
        return name + " <" + email + ">";
    }
}

public class Student extends Person {
    private final int grade;

    public Student(String name, String email, int grade) {
        super(name, email);    // run Person's constructor first
        this.grade = grade;
    }

    public int getGrade() { return grade; }
}
```

`Student extends Person` means:

- `Student` is a **subclass** (or child class) of `Person`.
- `Person` is the **superclass** (or parent class).
- A `Student` has everything a `Person` has, plus `grade` and `getGrade()`.

```java
Student s = new Student("Asha", "asha@school.in", 10);
s.getName()        // "Asha": inherited from Person
s.contactLine()    // "Asha <asha@school.in>"
s.getGrade()       // 10
```

## super(...) in constructors

A subclass constructor must first let the parent set itself up. `super(name, email)` calls the parent's constructor, and it must be the first statement. (Since Java 25 you may put simple statements, such as argument checks, before it, as long as they don't use `this`.)

If you don't write `super(...)`, Java inserts a call to the parent's no-argument constructor. If the parent doesn't have one, you get a compile error, which is a common source of confusion.

## protected

`private` members of the parent aren't accessible in the subclass, even though they're inherited. `protected` makes a member visible to subclasses (and to the same package). Above, `name` is `protected`, so `Student`'s methods could use it directly.

Many developers prefer to keep fields `private` even in parent classes and expose them through methods. That keeps the parent in control of its own data.

## "Is-a"

Inheritance should model an **is-a** relationship: a student *is a* person; a savings account *is a* bank account. If the sentence sounds wrong ("a car is an engine"), inheritance is the wrong tool. See [Composition over inheritance](info:composition).

## A subclass can be used where the parent is expected

Because a `Student` is a `Person`, you can use one anywhere a `Person` is needed:

```java
Person p = new Student("Asha", "asha@school.in", 10);   // fine

static void sendNewsletter(Person person) { ... }
sendNewsletter(new Student(...));   // fine
```

This is the foundation of [polymorphism](info:polymorphism), coming up shortly.

## Single inheritance

A Java class can extend **only one** class. (It can implement many interfaces, as you'll see.) If you don't write `extends`, the class extends `Object`, the root of all classes. See [The Object class](info:object-class).

## final classes

Marking a class `final` prevents anyone from extending it:

```java
public final class Money { ... }
```

`String` is final, for example. Final classes are safer: nobody can create a subclass that breaks their rules. Records and enums are implicitly final.

## Summary

- `class B extends A` makes B inherit A's fields and methods.
- Subclass constructors call `super(...)` first.
- `protected` members are visible to subclasses.
- Use inheritance only for genuine "is-a" relationships.
- A class extends exactly one class; `final` classes can't be extended.
