importance: 4

---

# Clean up the style

This program, saved as `main_program.java`, calculates the price of a ticket order. A customer can buy at most 5 tickets, so extra tickets are ignored. It works and prints `1250`, but it breaks almost every convention from the article:

```java
public class main_program {
    static int CalcTotal(int P, int q)
    {
        if(q>5){q=5;}
        return P*q;
    }

    public static void main(String[] args) {
        int x = CalcTotal(250, 7);
        System.out.println(x);
    }
}
```

Rewrite it in standard Java style. It should still print `1250`.
