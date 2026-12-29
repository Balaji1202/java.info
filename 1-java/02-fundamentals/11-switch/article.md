# The switch statement and expression

When you compare one value against many possible options, a long `if-else if` chain gets repetitive. `switch` handles this more cleanly.

## The switch expression (modern form)

```java
String day = "TUE";

String type = switch (day) {
    case "SAT", "SUN" -> "Weekend";
    case "MON", "TUE", "WED", "THU", "FRI" -> "Weekday";
    default -> "Unknown";
};

System.out.println(type);   // Weekday
```

How it works:

- `switch (day)` names the value to check.
- Each `case` lists one or more values, separated by commas.
- After `->` comes the result for that case.
- `default` handles everything else.
- Because it's an **expression**, it produces a value, which we store in `type`. Note the `;` after the closing brace.

You can switch on `int`, `char`, `String`, [enums](info:enums), and (as you'll see in [pattern matching](info:pattern-matching)) on types too.

### Running statements instead of producing a value

You can also use `switch` just to run code:

```java
switch (command) {
    case "start" -> startEngine();
    case "stop" -> stopEngine();
    default -> System.out.println("Unknown command: " + command);
}
```

### Multiple lines in a case: yield

If a case needs several statements before producing its value, use a block and `yield` the result:

```java
int discount = switch (tier) {
    case "GOLD" -> 20;
    case "SILVER" -> 10;
    default -> {
        System.out.println("No tier for " + tier);
        yield 0;
    }
};
```

### The compiler checks you covered every case

A switch expression must produce a value for every possible input. For strings and numbers that means you need a `default`. For enums, if you list every constant, the compiler knows you're done and doesn't require one. That's a great safety net: if someone adds a new enum value later, the compiler points out every switch that needs updating.

## The old switch statement

You'll meet the older form in existing code. It uses `:` instead of `->`:

```java
switch (day) {
    case "SAT":
    case "SUN":
        System.out.println("Weekend");
        break;
    case "MON":
        System.out.println("Ugh, Monday");
        break;
    default:
        System.out.println("Weekday");
}
```

The big trap here is **fall-through**: without `break`, execution continues into the next case.

```java
switch (n) {
    case 1:
        System.out.println("one");
        // forgot break!
    case 2:
        System.out.println("two");
        break;
}
// with n = 1, prints "one" AND "two"
```

The arrow form never falls through, which is one of the reasons it's preferred. Use `->` in new code.

## Summary

- `switch` compares one value against many cases.
- Prefer the arrow form `case X -> ...`; it doesn't fall through and can produce a value.
- Use `yield` to return a value from a multi-line case.
- The old `case X:` form needs `break` to avoid falling into the next case.
