```java
import java.util.Map;
import java.util.Optional;

public class Main {
    record Address(String city) { }
    record User(String id, String name, Address address) { }

    static final Map<String, User> USERS = Map.of(
            "u1", new User("u1", "Asha", new Address("Chennai")),
            "u2", new User("u2", "Ravi", null));

    static Optional<User> findUser(String id) {
        return Optional.ofNullable(USERS.get(id));
    }

    static String cityOf(String userId) {
        return findUser(userId)
                .map(User::address)
                .map(Address::city)
                .orElse("Unknown");
    }

    public static void main(String[] args) {
        System.out.println(cityOf("u1"));
        System.out.println(cityOf("u2"));
        System.out.println(cityOf("u9"));
    }
}
```

Output:

```
Chennai
Unknown
Unknown
```

`Map.get` returns `null` for a missing key, so `Optional.ofNullable` turns that into an empty `Optional`.

`map(User::address)` gives an empty `Optional` when the address is `null`: `map` treats a `null` result as "nothing". So both missing cases, no user and no address, flow down to the same `orElse("Unknown")`.
