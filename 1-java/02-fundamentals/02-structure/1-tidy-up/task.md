importance: 4

---

# Tidy up the code

This program compiles and runs, but it's hard to read:

```java
public class Main{public static void main(String[] args){
System.out.println("Order received");   System.out.println("Preparing order"); /* System.out.println("Debug: step 2"); */
System.out.println("Order shipped");}}
```

1. What does it print?
2. Rewrite it in the standard layout: one statement per line, each block indented by four spaces, and no leftover commented-out code.
