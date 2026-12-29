```java
static long extractErrors(Path log, Path report) throws IOException {
    long count = 0;
    try (BufferedReader reader = Files.newBufferedReader(log);
         BufferedWriter writer = Files.newBufferedWriter(report)) {
        String line;
        while ((line = reader.readLine()) != null) {
            if (line.contains(" ERROR ")) {
                writer.write(line);
                writer.newLine();
                count++;
            }
        }
    }
    return count;
}
```

The reader reads one line at a time, and the writer writes one line at a time, so memory use stays small however big the log is. Both are opened in the same try-with-resources, so both are closed even if something fails.

Searching for `" ERROR "` with spaces around it avoids matching other lines that happen to contain those letters, such as `INFO  Cleared ERRORS table`.

Don't use `Files.readAllLines` or `Files.readString` here: they load the whole file into memory.
