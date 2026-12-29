# Nested, inner and anonymous classes

A class can be declared inside another class. This keeps helper types close to where they're used and can hide them from the rest of the program.

## Static nested classes

A **static nested class** is a normal class that happens to live inside another one:

```java
public class Order {
    private final List<Line> lines = new ArrayList<>();

    public void add(String product, int qty) {
        lines.add(new Line(product, qty));
    }

    public static class Line {
        final String product;
        final int qty;

        Line(String product, int qty) {
            this.product = product;
            this.qty = qty;
        }
    }
}

Order.Line line = new Order.Line("pen", 2);   // from outside: OuterName.InnerName
```

It has no connection to any particular `Order` object. Use it for types that only make sense together with the outer class. Nested records, enums and interfaces are always static, which is why they're so convenient:

```java
public class Order {
    public enum Status { NEW, PAID, SHIPPED }
    public record Line(String product, int qty) { }
}
```

## Inner classes

Without `static`, a nested class is an **inner class**. Each instance is tied to an instance of the outer class and can use its fields directly:

```java
public class Playlist {
    private final List<String> songs = new ArrayList<>();

    public class Player {
        private int position = 0;

        public String next() {
            return songs.get(position++ % songs.size());   // uses the outer object's songs
        }
    }
}

Playlist playlist = new Playlist();
Playlist.Player player = playlist.new Player();   // note the unusual syntax
```

Inner classes hold a hidden reference to their outer object, which can keep it alive longer than expected. **Prefer static nested classes** unless you really need access to the outer instance.

## Local classes

A class (or record) can be declared inside a method, visible only there:

```java
static List<String> topScorers(Map<String, Integer> scores) {
    record Entry(String name, int score) { }
    return scores.entrySet().stream()
            .map(e -> new Entry(e.getKey(), e.getValue()))
            .sorted(Comparator.comparingInt(Entry::score).reversed())
            .limit(3)
            .map(Entry::name)
            .toList();
}
```

Local records are a neat way to name intermediate data without cluttering the rest of the program.

## Anonymous classes

An **anonymous class** is declared and instantiated in one expression, without a name:

```java
Comparator<String> byLength = new Comparator<>() {
    @Override
    public int compare(String a, String b) {
        return Integer.compare(a.length(), b.length());
    }
};
```

Before Java 8, this was the only way to pass behavior around, and you'll see lots of it in older code. Today, a lambda does the same in one line: `(a, b) -> Integer.compare(a.length(), b.length())`. Anonymous classes are still needed when the interface has more than one method to implement, or when you're extending a class rather than implementing an interface.

## Summary

- Static nested classes are ordinary classes scoped inside another; prefer them.
- Inner (non-static) classes are tied to an outer instance and can access its fields.
- Local classes and records live inside a method.
- Anonymous classes are mostly replaced by lambdas.
