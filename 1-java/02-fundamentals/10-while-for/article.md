# Loops: while and for

Loops repeat code. Java has several kinds; you'll use the `for` loop most.

## The while loop

```java
int count = 1;
while (count <= 3) {
    System.out.println("Count: " + count);
    count++;
}
```

Output:

```
Count: 1
Count: 2
Count: 3
```

The condition is checked **before** each repetition (called an *iteration*). When it becomes false, the loop ends. If it's false from the start, the body never runs.

If the condition never becomes false, the loop runs forever. Forgetting `count++` above would do exactly that. In IntelliJ, press the red stop button to end a runaway program.

## The do-while loop

`do-while` checks the condition **after** the body, so the body always runs at least once:

```java
Scanner in = new Scanner(System.in);
String answer;
do {
    System.out.print("Type 'yes' to continue: ");
    answer = in.nextLine();
} while (!answer.equals("yes"));
```

(`Scanner` reads what the user types; it needs `import java.util.Scanner;` at the top of the file. See [Input and output](info:input-output).)

It's useful for "ask until valid" situations, but rare otherwise.

## The for loop

When you know how many times to repeat, `for` puts everything in one line:

```java
for (int i = 1; i <= 3; i++) {
    System.out.println("Count: " + i);
}
```

The parentheses have three parts, separated by semicolons:

1. **Start**: `int i = 1` runs once, before the loop begins.
2. **Condition**: `i <= 3` is checked before each iteration.
3. **Step**: `i++` runs after each iteration.

It's exactly the `while` loop above, packed together. The variable `i` exists only inside the loop.

Counting from 0 is very common, because positions in arrays and lists start at 0:

```java
for (int i = 0; i < 5; i++) { ... }   // 0, 1, 2, 3, 4: five iterations
```

Counting down, or in steps:

```java
for (int i = 10; i > 0; i--) { ... }      // 10 down to 1
for (int i = 0; i <= 100; i += 10) { ... } // 0, 10, 20, ..., 100
```

## The for-each loop

To go through every item in an array or collection, there's a simpler form:

```java
String[] fruits = {"apple", "banana", "cherry"};

for (String fruit : fruits) {
    System.out.println(fruit);
}
```

Read the `:` as "in": *for each fruit in fruits*. You don't need a counter or to know the length. Use this form whenever you don't need the position number. You'll see it again with [arrays](info:arrays) and [collections](info:iterating).

## break and continue

`break` exits the loop immediately:

```java
for (int i = 1; i <= 100; i++) {
    if (i * i > 50) {
        System.out.println("First square over 50: " + i * i);
        break;
    }
}
```

`continue` skips the rest of the current iteration and moves to the next one:

```java
for (int i = 1; i <= 10; i++) {
    if (i % 2 == 0) {
        continue;   // skip even numbers
    }
    System.out.println(i);   // 1, 3, 5, 7, 9
}
```

## Nested loops

A loop can contain another loop. The inner loop runs completely for each iteration of the outer one:

```java
for (int row = 1; row <= 3; row++) {
    for (int col = 1; col <= 3; col++) {
        System.out.print(row * col + "\t");
    }
    System.out.println();
}
```

```
1	2	3
2	4	6
3	6	9
```

A plain `break` only exits the innermost loop. To exit an outer loop, give it a **label**:

```java
outer:
for (int row = 0; row < 10; row++) {
    for (int col = 0; col < 10; col++) {
        if (row * col == 42) {
            break outer;
        }
    }
}
```

Labels are rare. Often it's cleaner to move the nested loops into a method and `return` from it.

## Summary

- `while` repeats while a condition is true; `do-while` always runs at least once.
- `for (start; condition; step)` is the standard counting loop.
- `for (Type item : collection)` visits every element.
- `break` leaves a loop, `continue` skips to the next iteration.
