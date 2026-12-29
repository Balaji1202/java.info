# Regular expressions in Java

A **regular expression** (regex) is a pattern that describes text: "a word followed by digits", "something that looks like an email", "a date like 2026-03-15". Java supports them through `java.util.regex` and several `String` methods.

## Quick uses with String

```java
"2026-03-15".matches("\\d{4}-\\d{2}-\\d{2}")       // true: the WHOLE string matches
"a1b22c333".replaceAll("\\d+", "#")                 // "a#b#c#"
"one,  two,three".split(",\\s*")                    // ["one", "two", "three"]
```

Notice the double backslashes. In regex, `\d` means "a digit". In a Java string, a backslash must itself be escaped, so you write `"\\d"`. This is the single most confusing thing about regex in Java.

## Building blocks

| Pattern | Matches |
|---|---|
| `abc` | the exact text "abc" |
| `.` | any character (except a line break) |
| `\d`, `\w`, `\s` | a digit; a word character (letter, digit, `_`); whitespace |
| `\D`, `\W`, `\S` | the opposite of each |
| `[abc]` | one of a, b or c |
| `[a-z0-9]` | a character in a range |
| `[^0-9]` | any character except a digit |
| `^`, `$` | start and end of the text (or line, in multiline mode) |
| `\b` | a word boundary |

## Repetition

| Quantifier | Means |
|---|---|
| `*` | zero or more |
| `+` | one or more |
| `?` | zero or one (optional) |
| `{3}` | exactly 3 |
| `{2,5}` | 2 to 5 |
| `{2,}` | 2 or more |

Quantifiers are **greedy**: they match as much as possible. Add `?` to make them **lazy**, matching as little as possible: `<.+?>` matches a single HTML tag rather than everything from the first `<` to the last `>`.

## Pattern and Matcher

For anything beyond a quick check, compile the pattern once and use a `Matcher`:

```java
import java.util.regex.*;

Pattern ORDER_ID = Pattern.compile("ORD-(\\d{4})-(\\d+)");

Matcher m = ORDER_ID.matcher("Refund for ORD-2026-1187 and ORD-2025-42 requested");
while (m.find()) {
    System.out.println(m.group());     // ORD-2026-1187, then ORD-2025-42
    System.out.println(m.group(1));    // 2026, then 2025
    System.out.println(m.group(2));    // 1187, then 42
}
```

- `find()` looks for the next match anywhere in the text.
- `matches()` checks whether the whole text matches.
- Parentheses create **groups**; `group(1)` is the first one. `group()` or `group(0)` is the whole match.

Compiling is relatively expensive, so store `Pattern`s in `static final` fields when used repeatedly.

### Named groups

```java
Pattern DATE = Pattern.compile("(?<year>\\d{4})-(?<month>\\d{2})-(?<day>\\d{2})");
Matcher m = DATE.matcher("Due 2026-03-15");
if (m.find()) {
    int year = Integer.parseInt(m.group("year"));
}
```

### Streams of matches

```java
List<String> ids = ORDER_ID.matcher(text).results()
        .map(MatchResult::group)
        .toList();
```

## Flags

```java
Pattern.compile("hello", Pattern.CASE_INSENSITIVE);
Pattern.compile("^ERROR", Pattern.MULTILINE);     // ^ and $ match at each line
Pattern.compile("(?i)hello");                     // inline flag: case-insensitive
```

## Escaping special characters

These characters have special meaning: `. * + ? ^ $ ( ) [ ] { } | \`. To match them literally, escape with a backslash (`"\\."` for a dot), or quote a whole string:

```java
"1.5.2".split("\\.")              // ["1", "5", "2"]
Pattern.quote("a+b")              // matches the literal text "a+b"
```

## Readable regexes

Complex patterns get hard to read. Text blocks and the `COMMENTS` flag help:

```java
Pattern PHONE = Pattern.compile("""
        \\+?(\\d{1,3})     # country code, optional +
        [\\s-]?
        (\\d{5})           # first five digits
        [\\s-]?
        (\\d{5})           # last five digits
        """, Pattern.COMMENTS);
```

## When not to use a regex

- Validating emails "properly" with a regex is notoriously hard. A simple sanity check plus sending a confirmation email works better.
- Don't parse HTML, JSON or XML with regexes; use a real parser.
- Badly written patterns, like `(a+)+`, can take exponential time on some inputs (**catastrophic backtracking**), which attackers can exploit to freeze a server. Keep patterns simple, especially on user input.

## Summary

- `String.matches`, `replaceAll` and `split` cover quick uses; escape backslashes twice in Java strings.
- `Pattern.compile` + `Matcher.find()` + groups extract data; store compiled patterns in constants.
- Quantifiers are greedy; add `?` for lazy matching.
- Use real parsers for structured formats, and keep patterns simple.
