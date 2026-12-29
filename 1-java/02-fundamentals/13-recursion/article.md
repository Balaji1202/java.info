# Recursion and the call stack

A method can call other methods. It can also call **itself**. That's called **recursion**, and it's a natural way to solve problems that contain smaller copies of themselves: folders inside folders, comments with replies to replies, a family tree.

## A first example

The factorial of a number `n`, written `n!`, is `n × (n-1) × ... × 1`. So `4! = 4 × 3 × 2 × 1 = 24`.

Notice that `4! = 4 × 3!`. The problem contains a smaller version of itself. That translates directly into code:

```java
static long factorial(int n) {
    if (n <= 1) {
        return 1;                    // base case: stop here
    }
    return n * factorial(n - 1);     // recursive case: a smaller problem
}

System.out.println(factorial(4));    // 24
```

Every recursive method needs two parts:

1. A **base case** that answers directly, without recursing. Here: `n <= 1`.
2. A **recursive case** that calls itself with a problem that is closer to the base case. Here: `n - 1`.

## What happens when it runs

Each call waits for the call it made to finish:

```
factorial(4)
= 4 * factorial(3)
      = 3 * factorial(2)
            = 2 * factorial(1)
                  = 1               ← base case
            = 2 * 1 = 2
      = 3 * 2 = 6
= 4 * 6 = 24
```

## The call stack

How does Java remember where each call was? Every time a method is called, Java pushes a **frame** onto the **call stack**. The frame holds that call's parameters and local variables, and where to continue when it returns. When the call returns, its frame is popped.

While `factorial(1)` runs, the stack holds four frames:

```
┌──────────────────┐
│ factorial(n=1)   │  ← running now
├──────────────────┤
│ factorial(n=2)   │  waiting for the result
├──────────────────┤
│ factorial(n=3)   │  waiting
├──────────────────┤
│ factorial(n=4)   │  waiting
├──────────────────┤
│ main             │
└──────────────────┘
```

This is the same stack you see in a stack trace when an exception happens, and in the debugger's **Frames** panel (see [Debugging in the IDE](info:debugging)).

## Stack overflow

The stack has limited room: typically enough for some thousands to a few tens of thousands of frames, depending on how much each frame holds. If recursion never reaches its base case, or just goes too deep, the program crashes:

```java
static long broken(int n) {
    return n * broken(n - 1);   // no base case!
}
// Exception in thread "main" java.lang.StackOverflowError
```

So:

- Always make sure every path eventually reaches a base case.
- Avoid recursion that may go very deep (tens of thousands of levels), such as walking a long list one element per call. Use a loop instead.

## Recursion vs loops

Anything a loop can do, recursion can do, and the other way round. Factorial is clearer as a loop, in fact:

```java
static long factorial(int n) {
    long result = 1;
    for (int i = 2; i <= n; i++) {
        result *= i;
    }
    return result;
}
```

Java doesn't optimize recursion into loops, so loops are also a bit faster and can't overflow the stack.

Recursion shines when the **data itself is recursive**, like a tree. Here's a folder structure:

```java
record Folder(String name, List<Folder> children, int fileCount) { }

static int totalFiles(Folder folder) {
    int total = folder.fileCount();
    for (Folder child : folder.children()) {
        total += totalFiles(child);      // the same question, for each subfolder
    }
    return total;
}
```

The base case is hidden: a folder with no children simply doesn't recurse. Writing this with loops would need a manually managed stack or queue. The recursive version mirrors the shape of the data.

Other natural fits: parsing nested expressions, walking JSON or HTML trees, comment threads, menus with submenus, and divide-and-conquer algorithms like merge sort (see [Searching and sorting](info:searching-sorting)).

## Summary

- A recursive method calls itself on a smaller version of the problem.
- It needs a base case that stops the recursion.
- Each call adds a frame to the call stack; too many frames cause `StackOverflowError`.
- Use recursion for recursive data like trees; use loops for simple repetition.
