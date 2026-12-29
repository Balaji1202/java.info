# List and ArrayList

A `List` is an ordered sequence of items. You'll use it more than any other collection. `ArrayList` is the standard implementation.

## Creating and adding

```java
List<String> cart = new ArrayList<>();
cart.add("pen");
cart.add("notebook");
cart.add("pen");          // duplicates are fine
System.out.println(cart); // [pen, notebook, pen]
```

Unlike arrays, a list prints nicely and grows automatically.

## Accessing by position

Positions start at 0, as with arrays:

```java
cart.get(0)           // "pen"
cart.size()           // 3
cart.set(1, "eraser") // replace position 1
cart.add(0, "bag")    // insert at the front, shifting the rest right
```

Accessing a position that doesn't exist throws `IndexOutOfBoundsException`.

## Searching

```java
cart.contains("pen")      // true
cart.indexOf("pen")       // first position, or -1
cart.lastIndexOf("pen")
```

`contains` and `indexOf` use `equals` to compare items, so they work correctly with strings and with records. For your own classes, see [equals and hashCode](info:equals-hashcode).

## Removing

```java
cart.remove("pen");      // removes the FIRST "pen"
cart.remove(0);          // removes the item at position 0
cart.clear();            // removes everything
```

```warn header="remove(int) vs remove(Object)"
With a `List<Integer>`, `list.remove(1)` removes the item **at position 1**, not the number 1. To remove the value, write `list.remove(Integer.valueOf(1))`.
```

To remove all items that match a condition, use `removeIf` with a lambda (see [Lambda expressions](info:lambdas)):

```java
List<Integer> numbers = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
numbers.removeIf(n -> n % 2 == 0);    // [1, 3, 5]
```

## Looping

```java
for (String item : cart) {
    System.out.println(item);
}

for (int i = 0; i < cart.size(); i++) {
    System.out.println(i + ": " + cart.get(i));
}

cart.forEach(item -> System.out.println(item));
```

Don't add to or remove from a list while looping over it with a for-each loop. You'll get a `ConcurrentModificationException`. Use `removeIf`, or build a new list. More in [Iterating over collections](info:iterating).

## Sorting

```java
List<String> names = new ArrayList<>(List.of("Ravi", "Asha", "Meera"));
Collections.sort(names);            // [Asha, Meera, Ravi]
names.sort(null);                   // same: natural order
names.sort(Comparator.reverseOrder());
```

Sorting objects by a field, like users by age, is covered in [Sorting: Comparable and Comparator](info:sorting).

## Other useful methods

```java
List<String> sub = names.subList(0, 2);   // a view of positions 0 and 1
names.addAll(List.of("Zara", "Kiran"));
Collections.reverse(names);
Collections.shuffle(names);
Collections.max(names);
names.reversed()                          // Java 21+: a reversed view
names.getFirst()                          // Java 21+: same as get(0)
names.getLast()                           // Java 21+: same as get(size() - 1)
```

## ArrayList vs LinkedList

`ArrayList` stores items in an internal array that it resizes as needed. Reading by position is instant, and adding to the end is fast.

There's also `LinkedList`, which stores items as a chain of nodes. In theory it's faster for inserting in the middle, but in practice `ArrayList` is faster for almost everything. Use `ArrayList` unless you have measured a reason not to.

## Converting between arrays and lists

```java
String[] array = {"a", "b", "c"};
List<String> list = new ArrayList<>(Arrays.asList(array));
List<String> fixed = List.of(array);            // unmodifiable

String[] back = list.toArray(new String[0]);
```

## Summary

- `List<T> list = new ArrayList<>();` holds items in order, duplicates allowed.
- `add`, `get`, `set`, `remove`, `size`, `contains`, `indexOf` are the core methods.
- Use `removeIf` to remove matching items; don't modify a list inside a for-each loop over it.
- Prefer `ArrayList` over `LinkedList`.
