# Arrays

An **array** holds a fixed number of values of the same type, one after another. It's the most basic way to store a list of things.

## Creating arrays

```java
int[] scores = {90, 75, 82};                 // with values
String[] names = new String[3];              // three empty slots
double[] prices = new double[5];             // five slots, all 0.0
```

- The type is written `int[]`: "array of int".
- Once created, an array's **length is fixed**.
- Slots you don't fill get default values: `0`, `false`, or `null`.

## Accessing elements

Elements are numbered from **0** (the *index*):

```java
int[] scores = {90, 75, 82};

scores[0]          // 90: the first element
scores[2]          // 82: the last element
scores.length      // 3 (a field, not a method: no parentheses)

scores[1] = 80;    // change an element
scores[3] = 50;    // ArrayIndexOutOfBoundsException: there is no index 3
```

The last element is always at `length - 1`.

## Looping over arrays

```java
for (int i = 0; i < scores.length; i++) {
    System.out.println("Score " + i + ": " + scores[i]);
}

for (int score : scores) {       // when you don't need the index
    System.out.println(score);
}
```

## Printing an array

Printing an array directly gives something unhelpful:

```java
System.out.println(scores);                    // [I@1b6d3586 (the part after @ varies)
System.out.println(Arrays.toString(scores));   // [90, 80, 82]
```

The `Arrays` class (in `java.util`) has many helpers:

```java
import java.util.Arrays;

Arrays.sort(scores);                        // sorts in place: [80, 82, 90]
Arrays.fill(prices, 9.99);                  // set every element
int[] copy = Arrays.copyOf(scores, 5);      // copy, padded with zeros to length 5
Arrays.equals(a, b)                         // compare contents
Arrays.binarySearch(scores, 82)             // find in a sorted array
```

## Arrays are objects

An array variable holds a reference, just like other objects (see [Object references](info:references)):

```java
int[] a = {1, 2, 3};
int[] b = a;          // same array!
b[0] = 99;
System.out.println(a[0]);   // 99

int[] c = a.clone();  // a real copy
```

And `a == b` compares references; use `Arrays.equals(a, b)` for contents.

## Multi-dimensional arrays

An array can contain arrays, making a grid:

```java
int[][] grid = {
    {1, 2, 3},
    {4, 5, 6}
};

grid[1][2]        // 6: row 1, column 2
grid.length       // 2 rows
grid[0].length    // 3 columns

for (int[] row : grid) {
    System.out.println(Arrays.toString(row));
}
```

## Arrays or lists?

Arrays have a fixed size, few built-in features, and awkward printing and comparison. In everyday Java, you'll usually use an `ArrayList` instead, which grows as needed and has many useful methods. See [List and ArrayList](info:list).

Arrays still matter: `main` receives `String[] args`, some APIs use them, and they're the fastest option for large amounts of numbers.

## Summary

- `int[] a = {1, 2, 3};` or `new int[size]`. The size can't change.
- Indexes start at 0; the last is `length - 1`.
- Use `Arrays.toString`, `Arrays.sort` and `Arrays.equals`.
- Arrays are objects: assignment shares, `clone()` copies.
- For most purposes, prefer `ArrayList`.
