# StringBuilder and text blocks

Two more tools for working with text: `StringBuilder` for building strings efficiently, and text blocks for writing multi-line text.

## Why StringBuilder?

Because strings are immutable, every `+` creates a brand new string. In a loop, that adds up:

```java
String result = "";
for (int i = 0; i < 10_000; i++) {
    result += i + ",";   // copies the whole growing string every time
}
```

This copies ever-longer strings ten thousand times. `StringBuilder` is a **mutable** sequence of characters designed for building text piece by piece:

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10_000; i++) {
    sb.append(i).append(",");
}
String result = sb.toString();
```

This is dramatically faster for large loops.

## StringBuilder methods

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(", world");     // Hello, world
sb.append('!');           // Hello, world!
sb.insert(0, ">> ");      // >> Hello, world!
sb.reverse();             // !dlrow ,olleH >>
sb.setLength(0);          // clear it
sb.length();              // 0
```

`append` returns the builder itself, so calls can be chained, as you saw in [Methods and "this"](info:this-keyword).

```smart
You don't need `StringBuilder` for simple one-line joins like `"Hi " + name`. The compiler already makes those efficient. Use it when you build a string inside a loop.
```

For joining a list of items with a separator, there's an even simpler tool:

```java
String csv = String.join(",", List.of("a", "b", "c"));   // "a,b,c"
```

## Text blocks

Writing multi-line text with `\n` and `+` is ugly:

```java
String json = "{\n" +
        "  \"name\": \"Asha\",\n" +
        "  \"age\": 30\n" +
        "}";
```

A **text block** (Java 15+) is written between triple quotes:

```java
String json = """
        {
          "name": "Asha",
          "age": 30
        }
        """;
```

Rules:

- The opening `"""` must be followed by a line break.
- Quotes inside don't need escaping.
- **Indentation**: Java removes the common leading whitespace, based on the least-indented line (including the closing `"""`). So you can indent the block to match your code, and the result has no extra spaces.
- Where you put the closing `"""` decides whether there's a final line break. On its own line: yes. At the end of the last line of text: no.

Text blocks are perfect for SQL, JSON, HTML and long messages:

```java
String sql = """
        SELECT id, name
        FROM users
        WHERE active = true
        ORDER BY name
        """;
```

To insert values, combine with `formatted`:

```java
String greeting = """
        Dear %s,
        Your order #%d has shipped.
        """.formatted(name, orderId);
```

## Summary

- Use `StringBuilder` when building a string in a loop; call `toString()` at the end.
- `String.join` joins items with a separator.
- Text blocks `"""..."""` hold multi-line text without escapes, with indentation removed automatically.
