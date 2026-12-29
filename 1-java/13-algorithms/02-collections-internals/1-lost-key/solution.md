It prints (almost always):

```
null
false
```

`Sku` overrides `equals` but not `hashCode`, so it uses `Object`'s `hashCode`, which is different for every object. The two `new Sku("PEN-01")` objects are equal according to `equals`, but they have different hash codes. `get` computes the hash of the second object, looks in the bucket for that hash, and the stored key isn't there. `equals` never even gets called.

(Very rarely, the two hash codes could happen to land in the same bucket, and the lookup would work by luck. That's what makes this bug so confusing.)

The simplest fix is a record, which generates `equals` and `hashCode` from its components:

```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    record Sku(String code) { }

    public static void main(String[] args) {
        Map<Sku, Integer> stock = new HashMap<>();
        stock.put(new Sku("PEN-01"), 40);

        System.out.println(stock.get(new Sku("PEN-01")));
        System.out.println(stock.containsKey(new Sku("PEN-01")));
    }
}
```

Output:

```
40
true
```

With a regular class, override `hashCode` as well, for example `return code.hashCode();`. The rule: equal objects must have equal hash codes. See [equals and hashCode](info:equals-hashcode).
