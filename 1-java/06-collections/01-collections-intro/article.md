# Collections overview

Arrays have a fixed size and few features. Most real programs instead use **collections**: flexible containers from the `java.util` package that grow and shrink, and come with methods for searching, sorting and more.

## The three main kinds

| Kind | What it is | Typical class | Example use |
|---|---|---|---|
| **List** | an ordered sequence; duplicates allowed | `ArrayList` | items in a cart, in the order added |
| **Set** | a group of unique items | `HashSet` | tags on a post; IDs already seen |
| **Map** | key → value pairs | `HashMap` | username → user; word → count |

There are also **queues** for processing items in order (see [Queue, Deque and other collections](info:queue-deque)).

## Interfaces and implementations

Java separates *what* a collection does from *how* it does it:

- `List`, `Set` and `Map` are **interfaces**: they describe the operations (add, remove, get…).
- `ArrayList`, `HashSet` and `HashMap` are **implementations**: concrete classes that do the work in a particular way.

The standard style is to declare variables with the interface type and create them with an implementation:

```java
List<String> names = new ArrayList<>();
Set<Integer> seen = new HashSet<>();
Map<String, Integer> ages = new HashMap<>();
```

Code that uses `names` only relies on it being a `List`. If you later switch to a different implementation, nothing else changes. You'll understand interfaces fully in [Interfaces](info:interfaces).

## The angle brackets: generics

`List<String>` reads "a list of strings". The type in angle brackets says what the collection holds, and the compiler enforces it:

```java
List<String> names = new ArrayList<>();
names.add("Asha");
names.add(42);          // compile error
String first = names.get(0);   // no conversion needed
```

On the right, `new ArrayList<>()` uses the empty "diamond" `<>`: Java fills in the type from the left. Collections hold objects only, so use wrapper types for numbers: `List<Integer>`, not `List<int>`. Generics have their own section: [Generics, the basics](info:generics).

## Creating small collections quickly

```java
List<String> colors = List.of("red", "green", "blue");
Set<String> vowels = Set.of("a", "e", "i", "o", "u");
Map<String, Integer> stock = Map.of("pen", 10, "book", 3);
```

These are **unmodifiable**: you can't add or remove items. See [Immutable collections](info:immutable-collections). To get a changeable copy, wrap it: `new ArrayList<>(List.of("red", "green"))`.

## Methods all collections share

Lists, sets and queues all implement the `Collection` interface:

```java
c.size()             // number of items
c.isEmpty()
c.contains(x)
c.add(x)
c.remove(x)
c.clear()
c.addAll(other)
for (var item : c) { ... }   // loop over the items
```

(`Map` is separate, because it stores pairs.)

## Which one should I use?

A quick guide:

- Need items in order, possibly repeated, accessed by position? → **`List`** (`ArrayList`)
- Need to know quickly whether something is present, with no duplicates? → **`Set`** (`HashSet`)
- Need to look things up by a key? → **`Map`** (`HashMap`)

The next articles cover each in detail.

## Summary

- Collections are resizable containers: `List`, `Set`, `Map`.
- Declare with the interface, create with the implementation: `List<String> x = new ArrayList<>();`.
- The type in `<>` says what the collection holds; use wrappers for primitives.
- `List.of`, `Set.of` and `Map.of` create small unmodifiable collections.
