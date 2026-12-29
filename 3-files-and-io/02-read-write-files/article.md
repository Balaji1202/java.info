# Reading and writing files

For most tasks, the `Files` class reads or writes a whole file in one call. For large files, you process them line by line.

## Small files: all at once

```java
Path path = Path.of("notes.txt");

// Write (creates or replaces the file)
Files.writeString(path, "First line\nSecond line\n");

// Append
Files.writeString(path, "Third line\n", StandardOpenOption.APPEND);

// Read
String content = Files.readString(path);
List<String> lines = Files.readAllLines(path);

// Write lines
Files.write(path, List.of("one", "two", "three"));
```

These use **UTF-8** by default, which is what you want for text.

## Large files: line by line

Reading a multi-gigabyte log into memory would crash. Stream it instead:

```java
try (Stream<String> lines = Files.lines(Path.of("access.log"))) {
    long errors = lines.filter(line -> line.contains(" 500 ")).count();
    System.out.println(errors + " server errors");
}
```

Only one line at a time is in memory.

With a reader, for more control:

```java
try (BufferedReader reader = Files.newBufferedReader(Path.of("access.log"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        process(line);
    }
}
```

And for writing many lines:

```java
try (BufferedWriter writer = Files.newBufferedWriter(Path.of("report.csv"))) {
    writer.write("name,score");
    writer.newLine();
    for (Score s : scores) {
        writer.write(s.name() + "," + s.value());
        writer.newLine();
    }
}
```

## Binary files

Images, PDFs and other non-text files are read as bytes:

```java
byte[] data = Files.readAllBytes(Path.of("photo.jpg"));
Files.write(Path.of("copy.jpg"), data);

try (InputStream in = Files.newInputStream(Path.of("big.zip"));
     OutputStream out = Files.newOutputStream(Path.of("backup.zip"))) {
    in.transferTo(out);
}
```

## Streams vs readers

Java's classic I/O has two families:

- **InputStream / OutputStream** handle raw **bytes**.
- **Reader / Writer** handle **characters**, converting from and to bytes with a character encoding.

Use readers and writers for text, streams for everything else. (These I/O streams are unrelated to the `Stream` API from the functional programming section, despite the name.)

## Files inside your application: resources

Files in `src/main/resources` are packaged inside your JAR. They aren't regular files on disk once packaged, so `Path.of(...)` won't find them. Load them from the classpath:

```java
try (InputStream in = getClass().getResourceAsStream("/templates/welcome.txt")) {
    String text = new String(in.readAllBytes(), StandardCharsets.UTF_8);
}
```

`getResourceAsStream` returns `null` if there's no such resource, so a typo in the name shows up as a `NullPointerException`.

In Spring, inject a `Resource`: `@Value("classpath:templates/welcome.txt") Resource template`.

## Summary

- `Files.readString` / `writeString` / `readAllLines` for small text files.
- `Files.lines` or a `BufferedReader` for large files, line by line.
- Bytes: `readAllBytes`, `InputStream`, `OutputStream`; text: readers and writers, in UTF-8.
- Load bundled files from the classpath, not with `Path`.
