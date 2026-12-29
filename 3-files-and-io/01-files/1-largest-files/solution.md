```java
static List<Path> largestFiles(Path folder, int n) throws IOException {
    try (Stream<Path> all = Files.walk(folder)) {
        return all
                .filter(Files::isRegularFile)
                .sorted(Comparator.comparingLong(Main::sizeOf).reversed())
                .limit(n)
                .toList();
    }
}

private static long sizeOf(Path file) {
    try {
        return Files.size(file);
    } catch (IOException e) {
        throw new UncheckedIOException(e);
    }
}
```

`Files.walk` visits every file and folder, so `Files::isRegularFile` keeps only the files. The stream is closed by try-with-resources.

`Files.size` throws the checked `IOException`, which a lambda passed to `comparingLong` isn't allowed to throw. The small `sizeOf` helper wraps it in `UncheckedIOException`, the standard unchecked wrapper for I/O errors.
