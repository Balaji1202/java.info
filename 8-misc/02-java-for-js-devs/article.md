# Java for JavaScript developers

Many people come to Java from JavaScript or TypeScript. The syntax looks familiar, which helps, but the languages work differently underneath. This article maps what you know to its Java counterpart, and points out the traps.

## The big differences

| | JavaScript / TypeScript | Java |
|---|---|---|
| Typing | dynamic (TS: static, erased at build) | static, checked by the compiler, partly kept at run time |
| Running | interpreted / JIT in a JS engine | compiled to bytecode, run by the JVM |
| Code organization | functions and modules | everything inside classes |
| Concurrency | single thread + event loop, `async`/`await` | real multi-threading; blocking calls are normal |
| Equality | `===` | `==` for primitives and identity; `.equals()` for content |
| Missing value | `undefined` and `null` | only `null` (and `Optional`) |
| Numbers | one `number` type (plus `bigint`) | `int`, `long`, `double`, `BigDecimal`… |

## Syntax side by side

| JavaScript / TypeScript | Java |
|---|---|
| `let x = 5; const y = 6;` | `int x = 5; final int y = 6;` or `var x = 5;` |
| `` `Hi ${name}` `` | `"Hi " + name` or `"Hi %s".formatted(name)` |
| `const add = (a, b) => a + b;` | `BinaryOperator<Integer> add = (a, b) -> a + b;` |
| `function add(a, b) { }` | `static int add(int a, int b) { }` inside a class |
| `[1, 2, 3]` | `List.of(1, 2, 3)` or `new int[]{1, 2, 3}` |
| `arr.map(x => x * 2).filter(...)` | `list.stream().map(x -> x * 2).filter(...).toList()` |
| `{ name: "Asha", age: 30 }` | `new Person("Asha", 30)` with a `record Person(String name, int age)` |
| `new Map()` / object as dictionary | `new HashMap<>()` |
| `user?.address?.city ?? "none"` | `Optional.ofNullable(user).map(User::address).map(Address::city).orElse("none")` |
| `try { } catch (e) { }` | `try { } catch (SomeException e) { }` |
| `import { x } from "./mod"` | `import com.example.mod.X;` |
| `interface User { name: string }` (TS) | `record User(String name)` or `interface` (behavior) |
| <code>type Shape = Circle &#124; Square</code> (TS) | `sealed interface Shape permits Circle, Square` |
| `async`/`await` | blocking calls on (virtual) threads, or `CompletableFuture` |
| `npm` + `package.json` | Maven + `pom.xml` / Gradle + `build.gradle.kts` |
| `node_modules` | `~/.m2/repository` (shared cache) |
| Prisma / TypeORM | JPA / Hibernate + Spring Data |
| Express / NestJS | Spring Boot |
| Jest / Vitest | JUnit + AssertJ + Mockito |

## Traps for JavaScript developers

- **`==` on strings.** It compares references, not text. Always use `.equals()`. See [Comparisons](info:comparison).
- **Integer division.** `7 / 2` is `3`. See [Type conversions](info:type-conversions).
- **No truthiness.** `if (list)` doesn't compile; write `if (!list.isEmpty())`.
- **Types are real.** You can't add a property to an object at run time. Define a class or record with the fields you need, or use a `Map`.
- **Objects aren't JSON.** Converting to and from JSON goes through a library (Jackson), with classes describing the shape. See [JSON with Jackson](info:json).
- **Blocking is fine.** In Java, a thread waiting on a database call is normal; the server has many threads (or virtual threads). There's no event loop to keep free.
- **Shared state across requests.** A Spring service is a singleton used by many threads at once. Storing request data in a field is a bug. See [Beans and dependency injection](info:beans-di).
- **Checked exceptions.** The compiler may insist you handle an `IOException`. See [Checked and unchecked exceptions](info:checked-unchecked).
- **Classpath vs node_modules.** Libraries come from the build file. Don't add jars through IDE quick fixes. See [Dependencies and scopes](info:dependencies).

## A suggested path

If you already program in JavaScript, you can move quickly through Part 1. Pay closest attention to:

1. [Data types](info:types), [Comparisons](info:comparison) and [Object references, copying and null](info:references)
2. [Classes and objects](info:classes), [Records](info:records) and [Interfaces](info:interfaces)
3. [Collections](info:collections-intro) and [Streams](info:streams)
4. [Exceptions](info:exceptions) and [Checked and unchecked exceptions](info:checked-unchecked)
5. [Threads](info:threads) and [Virtual threads](info:virtual-threads)

Then go through Part 2 in order, starting with [Maven basics](info:maven) and [What are Spring and Spring Boot?](info:spring-intro).

## Summary

- Java is statically typed, class-based, compiled to bytecode and genuinely multi-threaded.
- Most JavaScript idioms have a direct Java counterpart: records for object literals, streams for array methods, Spring Boot for Express.
- Watch out for `==` on strings, integer division, missing truthiness and shared state in singletons.
