`final` only means the field always points to the same list. The list itself can still change:

1. The constructor keeps the caller's list. Whoever passed it in can still add to it (`input.add(...)`).
2. `songs()` hands out that same list, so any caller can change it (`p.songs().add(...)`).

Copy the list on the way in, with `List.copyOf`, which also makes the copy unmodifiable:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    record Playlist(String name, List<String> songs) {
        Playlist {
            songs = List.copyOf(songs);
        }
    }

    public static void main(String[] args) {
        List<String> input = new ArrayList<>(List.of("Intro", "Theme"));
        Playlist p = new Playlist("Focus", input);

        input.add("Sneaked in");
        System.out.println(p.songs());

        try {
            p.songs().add("Also sneaked in");
        } catch (UnsupportedOperationException e) {
            System.out.println("can't change it: " + e.getClass().getSimpleName());
        }
    }
}
```

Output:

```
[Intro, Theme]
can't change it: UnsupportedOperationException
```

One copy fixes both problems: the playlist no longer shares a list with the caller, and the list it returns can't be modified. `List.copyOf` also rejects `null` elements, which is usually what you want.
