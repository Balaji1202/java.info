importance: 4

---

# Will it compile?

Which of these methods compile? For each one that doesn't, say why. Assume the imports for `Files`, `Path`, `List` and `IOException` are in place.

```java
// 1
static void cancel() {
    throw new IllegalStateException("order already shipped");
}

// 2
static void cancel() {
    throw new Exception("order already shipped");
}

// 3
static String loadTemplate() throws IOException {
    return Files.readString(Path.of("email.txt"));
}

// 4
static void printAll(List<String> fileNames) {
    fileNames.forEach(name -> System.out.println(Files.readString(Path.of(name))));
}

// 5
static int parse(String s) {
    return Integer.parseInt(s);
}
```
