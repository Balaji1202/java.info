importance: 4

---

# A sales report

Using the `Report` class from the article:

```java
public abstract class Report {
    public final String generate() {
        return header() + "\n" + body() + "\n" + footer();
    }

    protected String header() { return "=== Report ==="; }
    protected abstract String body();
    protected String footer() { return "=== End ==="; }
}
```

write a `SalesReport` that receives a `List<Double>` of sale amounts in its constructor. Its body is a line with the number of sales and their total, and it uses its own header. For the sales `120.0`, `80.5` and `99.5`, `generate()` should return:

```
=== Sales report ===
3 sales, total 300.0
=== End ===
```

Which methods must you override, which can you override, and which can't you override?
