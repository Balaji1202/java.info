```java
import java.math.BigDecimal;
import java.util.List;
import tools.jackson.core.type.TypeReference;
import tools.jackson.databind.json.JsonMapper;

public class Main {

    record Order(String id, String customer, BigDecimal total) { }

    private static final JsonMapper MAPPER = JsonMapper.builder().build();

    static BigDecimal sumTotals(String json) {
        List<Order> orders = MAPPER.readValue(json, new TypeReference<List<Order>>() { });
        return orders.stream()
                .map(Order::total)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

- `TypeReference<List<Order>>` tells Jackson the element type, which `List.class` can't.
- `total` is a `BigDecimal`, not a `double`, because it's money: Jackson reads `12.50` exactly.
- Jackson 3 ignores the unknown `coupon` field by default. With Jackson 2 (`com.fasterxml.jackson.databind.ObjectMapper`), add `@JsonIgnoreProperties(ignoreUnknown = true)` to the record, and handle the checked `JsonProcessingException`.
- The mapper is created once and kept in a constant: it's thread-safe and relatively expensive to build.
