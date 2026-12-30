deep: true

---

# Java versions and what changed

This is a deep dive: a history of what each Java version added, useful when you read older code. You can skip it and continue with [Keep learning](info:keep-learning).

Java has evolved a lot, and real projects run on many different versions. Knowing roughly what arrived when helps you read older code and understand error messages like "records are not supported in -source 11".

## The release cadence

Since 2018, a new Java version is released every six months, in March and September. Some versions are **long-term support (LTS)** releases that vendors maintain for many years: Java 11 and 17 came three years apart, and since Java 17 there's a new LTS every two years (21, 25). Most companies run LTS versions.

| Version | Released | LTS |
|---|---|---|
| 8 | 2014 | ✓ |
| 11 | 2018 | ✓ |
| 17 | 2021 | ✓ |
| 21 | 2023 | ✓ |
| 25 | 2025 | ✓ |

Non-LTS versions (22, 23, 24, 26…) are production-ready, but are superseded six months later.

## What arrived when

Here's where the features in this tutorial came from.

**Java 8 (2014)**: the biggest change in Java's history.

- Lambdas, method references and functional interfaces
- Streams
- `Optional`
- `java.time` (`LocalDate`, `Instant`…)
- default methods in interfaces

**Java 9–11**

- Modules (9)
- `List.of`, `Set.of`, `Map.of` (9)
- `jshell` (9)
- `var` for local variables (10)
- `HttpClient` (11)
- `String` methods `isBlank`, `strip`, `lines`, `repeat` (11)
- running a single source file with `java File.java` (11)

**Java 12–17**

- switch expressions with `->` (14)
- text blocks (15)
- records (16)
- pattern matching for `instanceof` (16)
- `Stream.toList()` (16)
- sealed classes (17)
- helpful `NullPointerException` messages (14, on by default since 15)

**Java 18–21**

- UTF-8 by default everywhere (18)
- virtual threads (21)
- pattern matching for `switch` and record patterns (21)
- sequenced collections: `getFirst`, `getLast`, `reversed` (21)

**Java 22–25**

- unnamed variables and patterns, `_` (22)
- Markdown in Javadoc comments, `///` (23)
- [stream gatherers](info:gatherers), `Stream.gather` (24)
- compact source files and instance `main` methods, `IO.println` (25)
- module import declarations, `import module` (25)
- flexible constructor bodies: statements before `super(...)` (25)
- scoped values (25)

## Preview features

New language features often appear first as **preview features**: complete but not final, enabled with `--enable-preview`. They usually become standard a release or two later, sometimes with changes. Don't use preview features in production code. For example, [structured concurrency](info:structured-concurrency) is still a preview feature in Java 25.

## Which version should you use?

For new projects, use the **latest LTS**: Java 25 at the time of writing. Spring Boot 4 requires at least Java 17. Upgrading between LTS versions is usually smooth, thanks to Java's strong backward compatibility; the main work is upgrading libraries and frameworks alongside.

## Summary

- A new version every six months; LTS versions are 8, 11, 17, 21 and 25, now every two years.
- Java 8 brought lambdas, streams and `java.time`; 16–21 brought records, sealed types, pattern matching and virtual threads.
- Use the latest LTS for new projects; avoid preview features in production.
