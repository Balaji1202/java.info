# Coding style

Code is read far more often than it's written. Following the common Java style makes your code easy for anyone to read, including you, six months from now.

## Naming conventions

These conventions are followed almost universally in Java:

| Kind | Style | Examples |
|---|---|---|
| Classes, interfaces, records, enums | `PascalCase` | `BankAccount`, `HttpClient` |
| Methods | `camelCase`, usually verbs | `calculateTotal`, `isEmpty` |
| Variables, parameters, fields | `camelCase`, nouns | `itemCount`, `firstName` |
| Constants (`static final`) | `UPPER_SNAKE_CASE` | `MAX_RETRIES`, `DEFAULT_TIMEOUT` |
| Packages | all lowercase, reversed domain | `com.example.shop` |

Some more guidance:

- **Be descriptive.** `customerEmail` beats `ce` or `str2`.
- **Avoid abbreviations** unless they're universal (`id`, `url`, `html`).
- **Treat acronyms as words**: `HttpClient` and `userId` are more readable than `HTTPClient` and `userID`, and this is the more common modern style.
- **Booleans** read as yes/no questions: `isActive`, `hasChildren`, `canEdit`.
- Loop counters like `i` and `j` are fine for short loops.

## Formatting

- **Indent with 4 spaces.**
- **Braces**: the opening brace goes at the end of the line, not on its own line:

```java
if (ready) {
    start();
} else {
    waitAWhile();
}
```

- **One statement per line.**
- **Spaces around operators**: `a + b`, not `a+b`. A space after `if`, `for` and `while`: `if (x)`, not `if(x)`.
- **Line length**: keep lines under about 100–120 characters. Break long ones at a sensible point, such as before an operator or after a comma.
- **Blank lines** separate logical groups of code, like paragraphs in prose.

You don't need to do this by hand. **Reformat Code** in IntelliJ (Ctrl+Alt+L / ⌥⌘L) applies the standard style. Teams often add an automatic formatter, such as Spotless or google-java-format, to their build so everyone's code looks the same.

## Write small methods

A method that's longer than a screen is hard to understand. When a method does several things, split it:

```java
// Hard to follow
static void processOrder(Order order) {
    // 15 lines validating...
    // 20 lines calculating prices...
    // 10 lines sending emails...
}

// Easy to follow
static void processOrder(Order order) {
    validate(order);
    double total = calculateTotal(order);
    sendConfirmation(order, total);
}
```

The second version reads like a summary, and each helper can be understood and tested on its own.

## Avoid deep nesting

Deeply nested `if` statements push code to the right and make it hard to follow. Handle special cases first and return early:

```java
// Nested
static String describe(User user) {
    if (user != null) {
        if (user.isActive()) {
            if (user.isAdmin()) {
                return "active admin";
            }
            return "active user";
        }
    }
    return "inactive";
}

// Flat, with guard clauses
static String describe(User user) {
    if (user == null || !user.isActive()) {
        return "inactive";
    }
    return user.isAdmin() ? "active admin" : "active user";
}
```

## Avoid magic numbers

A number in the middle of code doesn't explain itself. Give it a name:

```java
if (password.length() < 8) { ... }        // why 8?

static final int MIN_PASSWORD_LENGTH = 8;
if (password.length() < MIN_PASSWORD_LENGTH) { ... }   // self-explanatory
```

## Consistency beats preference

If you join a project with a different style, follow the project's style. A codebase that looks like one person wrote it is much easier to work in than one with five competing styles.

## Summary

- Classes in `PascalCase`, methods and variables in `camelCase`, constants in `UPPER_SNAKE_CASE`.
- Indent with 4 spaces, braces on the same line, and let the IDE format for you.
- Keep methods small and flat; return early for special cases.
- Name your constants instead of using magic numbers.
