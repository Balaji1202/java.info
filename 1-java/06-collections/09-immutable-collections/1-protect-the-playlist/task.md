importance: 5

---

# Protect the playlist

A playlist allows at most a certain number of songs, but this class doesn't really enforce that:

```java
class Playlist {
    private final int maxSongs;
    private final List<String> songs = new ArrayList<>();

    Playlist(int maxSongs) {
        this.maxSongs = maxSongs;
    }

    public List<String> getSongs() {
        return songs;
    }
}

Playlist mix = new Playlist(3);
mix.getSongs().add("Song A");   // anyone can add any number of songs
```

Change it so that:

- the only way to add a song is a new method `addSong(String song)`, which throws an `IllegalStateException` when the playlist is full,
- `getSongs()` still returns the songs, but callers can't change the playlist through it.
