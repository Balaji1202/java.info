# Pattern matching in switch

You've met type patterns in [instanceof and pattern matching](info:instanceof). Java 21 extended pattern matching further, so that a `switch` can look inside records and test conditions. Combined with [sealed types](info:sealed), this gives a concise and fully compiler-checked way to work with structured data.

## Type patterns, recap

```java
String describe(Object o) {
    return switch (o) {
        case Integer i -> "int " + i;
        case String s -> "string " + s;
        default -> "other";
    };
}
```

## Record patterns: looking inside

A **record pattern** matches a record and extracts its components in one step:

```java
record Point(int x, int y) { }

String where(Object o) {
    return switch (o) {
        case Point(int x, int y) when x == 0 && y == 0 -> "origin";
        case Point(int x, int y) when y == 0 -> "on the x-axis at " + x;
        case Point(int x, int y) -> "at (" + x + ", " + y + ")";
        default -> "not a point";
    };
}
```

Patterns nest, so you can match deep structures:

```java
record Line(Point start, Point end) { }

if (shape instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
    double length = Math.hypot(x2 - x1, y2 - y1);
}
```

`var` in a pattern lets Java infer the component's type.

## Unnamed patterns (Java 22+)

When you don't need a component, write `_`:

```java
case Point(int x, _) -> "x is " + x;
```

## Putting it together: a tiny calculator

Sealed interfaces and records can model an expression tree, and a switch evaluates it:

```java
sealed interface Expr permits Num, Add, Mul, Neg { }
record Num(double value) implements Expr { }
record Add(Expr left, Expr right) implements Expr { }
record Mul(Expr left, Expr right) implements Expr { }
record Neg(Expr inner) implements Expr { }

static double eval(Expr e) {
    return switch (e) {
        case Num(double v) -> v;
        case Add(Expr l, Expr r) -> eval(l) + eval(r);
        case Mul(Expr l, Expr r) -> eval(l) * eval(r);
        case Neg(Expr inner) -> -eval(inner);
    };
}

// (2 + 3) * -4
Expr expr = new Mul(new Add(new Num(2), new Num(3)), new Neg(new Num(4)));
System.out.println(eval(expr));   // -20.0
```

There's no `default`: the compiler knows `Expr` has exactly four kinds, and checks that every one is handled.

## Primitive patterns

As of Java 25, patterns over primitive types such as `case int i when i > 0` are still a **preview** feature. They require `--enable-preview` and may change, so this tutorial doesn't rely on them.

## Summary

- Record patterns match a record and extract its components: `case Point(int x, int y)`.
- Patterns nest, can use `var`, and `_` ignores components you don't need.
- `when` adds conditions to a case.
- With sealed types, switches are exhaustive and checked by the compiler.
