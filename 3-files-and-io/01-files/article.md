# Files and paths

Java's modern file API lives in `java.nio.file`. Its two central types are `Path`, which represents a location, and `Files`, a class full of static methods for working with files.

## Path

A `Path` represents a file or folder location. It doesn't have to exist:

```java
import java.nio.file.Path;

Path notes = Path.of("notes.txt");                    // relative to the current folder
Path config = Path.of("/etc", "app", "config.yml");   // absolute, built from parts
Path home = Path.of(System.getProperty("user.home"));

notes.getFileName()          // notes.txt
config.getParent()           // /etc/app
config.toAbsolutePath()
home.resolve("Downloads").resolve("report.pdf")   // ~/Downloads/report.pdf
```

`resolve` joins paths using the correct separator for the operating system (`/` or `\`), so don't build paths by joining strings.

Relative paths are resolved against the **working directory**, the folder the program was started from. In IntelliJ that's usually the project root; in a JAR, wherever you ran `java -jar`. When a "file not found" puzzles you, print `notes.toAbsolutePath()` to see where Java is actually looking.

## Checking and inspecting

```java
import java.nio.file.Files;

Files.exists(notes)
Files.isDirectory(config)
Files.isReadable(notes)
Files.size(notes)                   // bytes
Files.getLastModifiedTime(notes)
```

## Creating, copying, moving, deleting

```java
Files.createDirectories(Path.of("out/reports/2026"));    // creates missing parent folders too
Files.createFile(Path.of("out/empty.txt"));

Files.copy(source, target);
Files.copy(source, target, StandardCopyOption.REPLACE_EXISTING);
Files.move(source, target, StandardCopyOption.REPLACE_EXISTING);

Files.delete(path);            // throws if it doesn't exist
Files.deleteIfExists(path);    // returns false if it didn't exist
```

All of these throw the checked `IOException` when something goes wrong: no permission, disk full, file in use. See [Checked and unchecked exceptions](info:checked-unchecked).

## Listing folders

```java
try (Stream<Path> entries = Files.list(Path.of("."))) {
    entries.forEach(System.out::println);
}

// All .java files, in all subfolders
try (Stream<Path> all = Files.walk(Path.of("src"))) {
    List<Path> javaFiles = all
            .filter(p -> p.toString().endsWith(".java"))
            .toList();
}
```

These streams hold open folder handles, so use try-with-resources.

## Temporary files

```java
Path tmp = Files.createTempFile("upload-", ".csv");
Path tmpDir = Files.createTempDirectory("work-");
```

## The old File class

Older code uses `java.io.File`. It still works, but `Path` and `Files` give better error messages and more features. Convert when needed with `file.toPath()` and `path.toFile()`.

## Summary

- `Path.of(...)` describes a location; `resolve` joins paths safely.
- `Files` creates, copies, moves, deletes and inspects files.
- Relative paths depend on the working directory; check with `toAbsolutePath()`.
- Close the streams from `Files.list` and `Files.walk`.
