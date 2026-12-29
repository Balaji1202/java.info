# equals and hashCode

You've seen that `==` checks whether two references point to the same object, while `equals` checks whether two objects are "equal". But what does equal mean for a class you wrote? Java can't guess, so you have to tell it.

## The default behavior

Every class inherits `equals` from the `Object` class (see [The Object class](info:object-class)). The default just uses `==`:

```java
class Point {
    final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

Point a = new Point(1, 2);
Point b = new Point(1, 2);
a.equals(b)   // false: different objects

List<Point> points = new ArrayList<>();
points.add(new Point(1, 2));
points.contains(new Point(1, 2));   // false!
```

That's rarely what you want for value-like classes.

## Overriding equals

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;                    // same object
    if (!(o instanceof Point other)) return false; // wrong type or null
    return x == other.x && y == other.y;           // compare fields
}
```

- `@Override` tells the compiler you intend to replace an inherited method; it catches typos. See [Method overriding and super](info:overriding).
- The parameter is `Object`, not `Point`. Writing `equals(Point o)` creates a different method that collections won't call.
- `o instanceof Point other` checks the type and, if it matches, gives you a `Point` variable named `other`. See [instanceof and pattern matching](info:instanceof).
- For object fields, compare with `Objects.equals(a, b)`, which handles `null` safely.

## Overriding hashCode

**If you override `equals`, you must also override `hashCode`.** The rule:

> If two objects are equal according to `equals`, they must return the same `hashCode`.

`HashSet` and `HashMap` use `hashCode` to decide where to look for an item, and only then call `equals`. If two equal objects had different hash codes, the set would look in the wrong place and not find the item:

```java
Set<Point> set = new HashSet<>();
set.add(new Point(1, 2));
set.contains(new Point(1, 2));   // false if hashCode isn't overridden!
```

`Objects.hash` makes it easy:

```java
@Override
public int hashCode() {
    return Objects.hash(x, y);
}
```

Use the same fields in `hashCode` as in `equals`.

## The easy way: records and the IDE

Writing these by hand is error-prone. Two better options:

1. **Use a record.** `record Point(int x, int y) {}` generates correct `equals` and `hashCode` automatically. If your class is a simple data holder, this is the best choice.
2. **Let IntelliJ generate them**: **Code → Generate… → equals() and hashCode()** (Alt+Insert / ⌘N) and pick the fields.

## Which fields?

Include the fields that define the object's identity as a value. For a `Point`, that's `x` and `y`. For a `User` in a database, often just the `id`. Leave out caches, timestamps of when it was loaded, and similar incidental data.

```warn header="Don't change objects while they're in a set or map key"
If you change a field used in `hashCode` after putting an object into a `HashSet` (or using it as a `HashMap` key), the collection can no longer find it. That's another reason to prefer immutable objects like records.
```

## Summary

- The default `equals` compares references. Override it for value-like classes.
- Always override `hashCode` together with `equals`, using the same fields.
- `HashSet`, `HashMap`, `contains` and `indexOf` all depend on these methods.
- Records generate both correctly; otherwise let the IDE generate them.
