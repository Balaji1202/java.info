# Debugging in the IDE

Every programmer writes bugs. What separates beginners from experienced developers is how quickly they find them. The most powerful tool for that is the **debugger**, which lets you pause a running program and look inside it.

## Reading error messages first

When a Java program crashes, it prints a **stack trace**:

```
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at Main.average(Main.java:12)
	at Main.main(Main.java:5)
```

Read it from the top:

1. **What happened**: `ArithmeticException: / by zero`.
2. **Where**: the first `at` line is where the error occurred, `Main.java` line 12, inside the method `average`.
3. **How we got there**: each following line is the caller. `main` (line 5) called `average`.

In IntelliJ, the file names in a stack trace are clickable links. Most bugs can be found just by reading the message and going to that line.

## Print debugging

The simplest technique is adding print statements to see values:

```java
System.out.println("DEBUG total=" + total + " count=" + count);
```

It works, but you have to guess what to print, re-run each time, and remember to remove the lines afterwards. The debugger is usually faster.

## Using the debugger

### 1. Set a breakpoint

Click in the gutter (the area left of the line numbers) next to a line. A red dot appears. That's a **breakpoint**: the program will pause just *before* running that line.

### 2. Start in debug mode

Instead of the ▶ Run button, click the 🐞 **Debug** button (or Shift+F9 / ⌃D). The program runs normally until it reaches a breakpoint, then freezes.

### 3. Look around

When paused, the **Debug** panel shows:

- **Variables**: every variable in scope and its current value. Objects can be expanded to see their fields.
- **Frames**: the call stack, the chain of method calls that led here. Click a frame to see that method's variables.

IntelliJ also shows values right in the editor, next to each line.

### 4. Step through the code

| Action | Shortcut (Win/Linux · macOS) | What it does |
|---|---|---|
| Step Over | F8 | Run the current line and stop at the next one. |
| Step Into | F7 | If the line calls a method, go inside it. |
| Step Out | Shift+F8 | Finish the current method and return to the caller. |
| Resume | F9 · ⌥⌘R | Run until the next breakpoint. |

Watching variables change one line at a time almost always reveals where reality differs from what you expected.

### 5. Evaluate expressions

While paused, press Alt+F8 (⌥F8) to open **Evaluate Expression**. You can type any Java expression, like `items.size()` or `total / count`, and see the result using the program's current state.

## Conditional breakpoints

If a bug only happens on the 500th time through a loop, stopping every time is painful. Right-click a breakpoint and add a **condition**, such as `i == 499` or `name.equals("Ravi")`. The program pauses only when the condition is true.

## A debugging mindset

1. **Reproduce** the bug reliably. Find the exact input that causes it.
2. **Form a guess** about what's wrong.
3. **Check** the guess with the debugger or a print. Don't change code based on a hunch.
4. **Fix** it, then confirm the original input now works.
5. **Add a test** so it can't come back. See [Automated testing with JUnit](info:testing-junit).

And if you're stuck, explain the problem out loud, line by line, to someone (or to a rubber duck on your desk). It's surprising how often you spot the bug halfway through the explanation.

## Summary

- Read stack traces from the top: what went wrong, then where.
- Set breakpoints by clicking the gutter, then run in **Debug** mode.
- Step Over (F8), Step Into (F7) and inspect variables to find where things go wrong.
- Conditional breakpoints pause only when a condition holds.
