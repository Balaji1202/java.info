importance: 5

---

# A leaky playlist

This class looks immutable: it's `final`, its fields are `private final`, and it has no setters.

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    static final class Playlist {
        private final String name;
        private final List<String> songs;

        Playlist(String name, List<String> songs) {
            this.name = name;
            this.songs = songs;
        }

        public List<String> songs() { return songs; }
    }

    public static void main(String[] args) {
        List<String> input = new ArrayList<>(List.of("Intro", "Theme"));
        Playlist p = new Playlist("Focus", input);

        input.add("Sneaked in");            // way 1: change the list we passed in
        p.songs().add("Also sneaked in");   // way 2: change the list we got back

        System.out.println(p.songs());
    }
}
```

But the program prints:

```
[Intro, Theme, Sneaked in, Also sneaked in]
```

Explain the two ways the playlist was changed from outside, and make `Playlist` truly immutable. Use a record.
