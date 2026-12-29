```java
import java.util.List;
import java.util.function.Predicate;

public class Main {
    public static void main(String[] args) {
        Predicate<String> notBlank = s -> !s.isBlank();
        Predicate<String> rightLength = s -> s.length() >= 3 && s.length() <= 15;
        Predicate<String> lettersAndDigits = s -> s.chars().allMatch(Character::isLetterOrDigit);

        Predicate<String> validUsername = notBlank.and(rightLength).and(lettersAndDigits);

        for (String name : List.of("asha99", "al", "ravi kumar", "   ", "meera_k", "kiran2026")) {
            System.out.println("'" + name + "' -> " + validUsername.test(name));
        }
    }
}
```

Output:

```
'asha99' -> true
'al' -> false
'ravi kumar' -> false
'   ' -> false
'meera_k' -> false
'kiran2026' -> true
```

`and` returns a new predicate that's true only when both are true. It also stops at the first rule that fails, just like `&&`.

Keeping each rule separate means each one has a name and can be tested and reused on its own. You could, for example, use `rightLength` for display names too.

`s.chars()` gives the characters as an `IntStream`, and `allMatch` checks that every one is a letter or digit. You'll meet streams properly in [Streams, introduction](info:streams).
