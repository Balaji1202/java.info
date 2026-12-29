```java
import java.util.HashSet;
import java.util.Set;

public class Main {
    static String firstRepeatedWord(String text) {
        Set<String> seen = new HashSet<>();
        for (String word : text.toLowerCase().split(" ")) {
            if (!seen.add(word)) {
                return word;
            }
        }
        return null;
    }

    public static void main(String[] args) {
        System.out.println(firstRepeatedWord("the cat sat on the mat"));
        System.out.println(firstRepeatedWord("Ask not what your country can do for you ask what you can do"));
        System.out.println(firstRepeatedWord("every word here is unique"));
    }
}
```

Output:

```
the
ask
null
```

`seen.add(word)` returns `false` when the word is already in the set, which is exactly the moment it repeats. Checking a `HashSet` is fast however many words it holds, so the method goes through the text once.

In the second example, "what" also repeats, but "ask" is the first word whose second appearance comes up while reading.
