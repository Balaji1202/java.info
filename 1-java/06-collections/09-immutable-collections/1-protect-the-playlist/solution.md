```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        Playlist mix = new Playlist(3);
        mix.addSong("Song A");
        mix.addSong("Song B");

        List<String> songs = mix.getSongs();
        try {
            songs.add("Sneaky song");
        } catch (UnsupportedOperationException e) {
            System.out.println("Can't change the playlist from outside");
        }

        mix.addSong("Song C");
        try {
            mix.addSong("Song D");
        } catch (IllegalStateException e) {
            System.out.println("Error: " + e.getMessage());
        }
        System.out.println(mix.getSongs());
        System.out.println(songs);
    }
}

class Playlist {
    private final int maxSongs;
    private final List<String> songs = new ArrayList<>();

    Playlist(int maxSongs) {
        this.maxSongs = maxSongs;
    }

    public void addSong(String song) {
        if (songs.size() >= maxSongs) {
            throw new IllegalStateException("playlist is full");
        }
        songs.add(song);
    }

    public List<String> getSongs() {
        return List.copyOf(songs);
    }
}
```

Output:

```
Can't change the playlist from outside
Error: playlist is full
[Song A, Song B, Song C]
[Song A, Song B]
```

- `getSongs()` returns `List.copyOf(songs)`: an unmodifiable copy. Calling `add` on it throws `UnsupportedOperationException`, and the real list is untouched.
- `addSong` is now the only way in, so it can enforce the limit.
- The last line shows that `copyOf` is a snapshot: `songs` was taken before "Song C" was added and doesn't change afterwards. `Collections.unmodifiableList(songs)` would instead return a live view that shows later additions.
