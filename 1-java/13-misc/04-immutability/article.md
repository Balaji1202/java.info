# Immutability

An **immutable** object can't change after it's created. `String`, `Integer`, `LocalDate`, `BigDecimal` and records with immutable fields are all immutable. Designing your own classes this way makes programs simpler and safer.

## Why immutability helps

- **Easier to reason about.** If an object can't change, you never wonder who modified it, or when.
- **Safe to share.** You can pass an immutable object anywhere, store it in collections, use it as a map key, and share it between threads, with no copying and no locks.
- **Validated once.** Check the values in the constructor, and the object stays valid forever.

## Making a class immutable

1. Make all fields `private final`.
2. Don't provide setters.
3. Make the class `final` (or a record) so subclasses can't add mutable state.
4. If a field holds a mutable object, such as a list, make a defensive copy on the way in and don't hand out the original.

```java
public final class Team {
    private final String name;
    private final List<String> members;

    public Team(String name, List<String> members) {
        this.name = name;
        this.members = List.copyOf(members);   // copy: later changes to the caller's list don't affect us
    }

    public String name() { return name; }
    public List<String> members() { return members; }   // already unmodifiable
}
```

Or as a record:

```java
public record Team(String name, List<String> members) {
    public Team {
        members = List.copyOf(members);
    }
}
```

Without the copy, a record holding a `List` is only shallowly immutable: the caller could still modify the list it passed in.

## "Changing" an immutable object

You create a new one with the changes. These are often called **withers**:

```java
public record Team(String name, List<String> members) {
    public Team withMember(String member) {
        var updated = new ArrayList<>(members);
        updated.add(member);
        return new Team(name, updated);
    }
}

Team t2 = t1.withMember("Kiran");   // t1 is unchanged
```

That's how `String` and `LocalDate` work: `date.plusDays(1)` returns a new date.

## When mutability is fine

Not everything should be immutable. Objects that represent something changing over time (a shopping cart being filled, a game's state, a builder assembling a value) are naturally mutable, and so are JPA entities. The guideline is: **make things immutable unless there's a good reason not to**, and keep mutable state contained in as few places as possible.

## Summary

- Immutable objects never change after construction: `private final` fields, no setters, final class or record.
- Copy mutable inputs like lists with `List.copyOf`.
- "Modify" by returning a new object.
- Default to immutability; use mutable objects where change is the point.
