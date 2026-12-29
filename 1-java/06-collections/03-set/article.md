# Set and HashSet

A `Set` is a collection of **unique** items. Adding something that's already there does nothing. Sets are also very fast at answering "is this item in here?"

## Basic use

```java
Set<String> tags = new HashSet<>();
tags.add("java");
tags.add("backend");
tags.add("java");          // already present: ignored

System.out.println(tags.size());           // 2
System.out.println(tags.contains("java")); // true
tags.remove("backend");
```

`add` returns `true` if the item was added and `false` if it was already there, which is handy:

```java
Set<String> seen = new HashSet<>();
for (String email : emails) {
    if (!seen.add(email)) {
        System.out.println("Duplicate: " + email);
    }
}
```

## Why is contains fast?

To check whether a `List` contains something, Java looks at every item one by one. With a million items, that's a million comparisons.

A `HashSet` uses each item's **hash code**, a number computed from its contents, to jump almost directly to where the item would be stored. The check takes about the same time whether the set holds ten items or ten million. This only works correctly if the items' class defines `equals` and `hashCode` properly. Strings, numbers and records do; for your own classes, see [equals and hashCode](info:equals-hashcode).

## Order: HashSet, LinkedHashSet, TreeSet

| Implementation | Iteration order | Use when |
|---|---|---|
| `HashSet` | no particular order | you only care about uniqueness and fast lookup |
| `LinkedHashSet` | the order items were added | you want uniqueness but also a predictable order |
| `TreeSet` | sorted | you need items sorted |

```java
Set<String> hash = new HashSet<>(List.of("pear", "apple", "fig"));
Set<String> linked = new LinkedHashSet<>(List.of("pear", "apple", "fig"));
Set<String> tree = new TreeSet<>(List.of("pear", "apple", "fig"));

System.out.println(hash);    // some order, e.g. [apple, pear, fig]
System.out.println(linked);  // [pear, apple, fig]
System.out.println(tree);    // [apple, fig, pear]
```

Never rely on `HashSet` order; it can differ between Java versions and runs.

## Removing duplicates from a list

```java
List<String> withDupes = List.of("a", "b", "a", "c", "b");
List<String> unique = new ArrayList<>(new LinkedHashSet<>(withDupes));
// [a, b, c]: duplicates gone, original order kept
```

## Set operations

```java
Set<String> a = new HashSet<>(Set.of("java", "sql", "git"));
Set<String> b = Set.of("git", "docker", "java");

Set<String> union = new HashSet<>(a);
union.addAll(b);          // java, sql, git, docker (in some order)

Set<String> common = new HashSet<>(a);
common.retainAll(b);      // java, git (in some order)

Set<String> onlyA = new HashSet<>(a);
onlyA.removeAll(b);       // [sql]
```

Note how each operation starts from a copy, since these methods modify the set they're called on.

## TreeSet extras

A `TreeSet` keeps items sorted and can answer range questions:

```java
TreeSet<Integer> scores = new TreeSet<>(List.of(55, 90, 72, 81));
scores.first()          // 55
scores.last()           // 90
scores.ceiling(75)      // 81: smallest score >= 75
scores.headSet(80)      // [55, 72]: scores below 80
```

## Summary

- A `Set` holds unique items; `add` ignores duplicates and returns `false` for them.
- `HashSet` gives very fast `contains`, with no guaranteed order.
- `LinkedHashSet` keeps insertion order; `TreeSet` keeps items sorted.
- `addAll`, `retainAll` and `removeAll` compute union, intersection and difference.
