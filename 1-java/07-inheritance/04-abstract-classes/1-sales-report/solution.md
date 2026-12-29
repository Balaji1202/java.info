```java
import java.util.List;

public class Main {
    static abstract class Report {
        public final String generate() {
            return header() + "\n" + body() + "\n" + footer();
        }

        protected String header() { return "=== Report ==="; }
        protected abstract String body();
        protected String footer() { return "=== End ==="; }
    }

    static class SalesReport extends Report {
        private final List<Double> sales;

        SalesReport(List<Double> sales) { this.sales = sales; }

        @Override
        protected String header() { return "=== Sales report ==="; }

        @Override
        protected String body() {
            double total = 0;
            for (double s : sales) {
                total += s;
            }
            return sales.size() + " sales, total " + total;
        }
    }

    public static void main(String[] args) {
        Report report = new SalesReport(List.of(120.0, 80.5, 99.5));
        System.out.println(report.generate());
    }
}
```

Output:

```
=== Sales report ===
3 sales, total 300.0
=== End ===
```

- `body()` is abstract, so `SalesReport` **must** override it. Otherwise the compiler reports that `SalesReport` is not abstract and does not override `body()`.
- `header()` and `footer()` have a default body, so overriding them is **optional**. We replace the header and keep the footer.
- `generate()` is `final`, so it **can't** be overridden. Every report follows the same steps; subclasses only fill in the parts.
