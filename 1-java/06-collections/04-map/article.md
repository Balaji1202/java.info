# Map and HashMap

A `Map` stores **key → value** pairs. You look up a value by its key, like looking up a word in a dictionary. Maps are among the most useful data structures in programming.

## Basic use

```java
Map<String, Integer> stock = new HashMap<>();

stock.put("pen", 10);       // add a pair
stock.put("book", 3);
stock.put("pen", 12);       // same key: replaces the value

stock.get("pen")            // 12
stock.get("lamp")           // null: no such key
stock.containsKey("book")   // true
stock.remove("book");
stock.size()                // 1
```

Keys are unique; values don't have to be. `Map<String, Integer>` means keys are `String`s and values are `Integer`s.

## Handling missing keys

`get` returns `null` for a missing key, which can cause `NullPointerException`s. Better options:

```java
int lamps = stock.getOrDefault("lamp", 0);   // 0 if missing

stock.putIfAbsent("lamp", 5);   // only adds if the key isn't there yet
```

## Counting things

Counting how often each item appears is a classic map task:

```java
String text = "the cat and the hat and the bat";
Map<String, Integer> counts = new HashMap<>();

for (String word : text.split(" ")) {
    counts.put(word, counts.getOrDefault(word, 0) + 1);
}
System.out.println(counts);   // {the=3, bat=1, and=2, cat=1, hat=1} (order may vary)
```

The `merge` method does the same in one call:

```java
counts.merge(word, 1, Integer::sum);   // add 1, or start at 1 if missing
```

(`Integer::sum` is a method reference; see [Method references](info:method-references).)

## Grouping things

Another classic: a map whose values are lists.

```java
Map<String, List<String>> byCity = new HashMap<>();

byCity.computeIfAbsent("Chennai", k -> new ArrayList<>()).add("Asha");
byCity.computeIfAbsent("Chennai", k -> new ArrayList<>()).add("Ravi");
byCity.computeIfAbsent("Pune", k -> new ArrayList<>()).add("Meera");
// {Chennai=[Asha, Ravi], Pune=[Meera]}
```

`computeIfAbsent` returns the existing list for the key, or creates and stores a new one if there isn't one yet.

## Looping over a map

```java
for (Map.Entry<String, Integer> entry : stock.entrySet()) {
    System.out.println(entry.getKey() + " → " + entry.getValue());
}

for (String key : stock.keySet()) { ... }
for (Integer value : stock.values()) { ... }

stock.forEach((key, value) -> System.out.println(key + ": " + value));
```

`entrySet()` is the efficient way when you need both keys and values. With `var`, the first loop becomes `for (var entry : stock.entrySet())`.

## Order: HashMap, LinkedHashMap, TreeMap

Just like sets:

| Implementation | Key order |
|---|---|
| `HashMap` | no particular order |
| `LinkedHashMap` | insertion order |
| `TreeMap` | sorted by key |

```java
Map<String, Integer> sorted = new TreeMap<>(stock);
```

## Keys must have good equals and hashCode

A `HashMap` finds keys using `hashCode` and `equals`, exactly like a `HashSet`. Strings, numbers, enums and records make great keys. If you use your own class as a key, it must implement both methods correctly ([equals and hashCode](info:equals-hashcode)), and you must not change a key object after putting it in the map.

## Summary

- `Map<K, V>` stores key → value pairs; keys are unique.
- `put`, `get`, `containsKey`, `remove`, `getOrDefault`.
- `merge` is great for counting; `computeIfAbsent` for grouping into lists.
- Loop with `entrySet()` or `forEach((k, v) -> ...)`.
- `HashMap` is unordered; `LinkedHashMap` keeps insertion order; `TreeMap` sorts by key.
