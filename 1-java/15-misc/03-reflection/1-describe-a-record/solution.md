```java
import java.lang.reflect.RecordComponent;

public class Main {
    record Order(long id, String customer, double total) { }
    record Point(int x, int y) { }

    static String describe(Object obj) throws ReflectiveOperationException {
        Class<?> type = obj.getClass();
        if (!type.isRecord()) {
            return type.getSimpleName() + " (not a record)";
        }
        StringBuilder sb = new StringBuilder(type.getSimpleName()).append(":");
        for (RecordComponent c : type.getRecordComponents()) {
            Object value = c.getAccessor().invoke(obj);   // calls order.id(), order.customer()...
            sb.append("\n  ").append(c.getName()).append(" = ").append(value);
        }
        return sb.toString();
    }

    public static void main(String[] args) throws ReflectiveOperationException {
        System.out.println(describe(new Order(7, "Asha", 249.5)));
        System.out.println(describe(new Point(3, 4)));
        System.out.println(describe("hello"));
    }
}
```

Output:

```
Order:
  id = 7
  customer = Asha
  total = 249.5
Point:
  x = 3
  y = 4
String (not a record)
```

- `getRecordComponents()` returns the components in the order they're declared in the record header, which is what we want for printing.
- Each `RecordComponent` knows its accessor method, so `getAccessor().invoke(obj)` calls `id()`, `customer()` and so on. The accessors are public, so there's no need for `setAccessible`.
- `invoke` can throw checked reflection exceptions, which is why `describe` declares `throws ReflectiveOperationException`.

Libraries such as Jackson do something very similar to turn records into JSON.
