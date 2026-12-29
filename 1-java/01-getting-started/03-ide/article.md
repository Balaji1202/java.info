# Code editors and IDEs

You can write Java in any text editor, but almost every Java developer uses an **IDE**, an Integrated Development Environment. An IDE understands your code: it completes names as you type, highlights mistakes before you run anything, renames things safely across a whole project, and lets you step through a running program.

For Java, a good IDE makes a huge difference, so it's worth setting one up from day one.

## IntelliJ IDEA (recommended)

[IntelliJ IDEA](https://www.jetbrains.com/idea/) by JetBrains is the most popular Java IDE. It now comes as a single download: the core features, which are all you need for this tutorial and for most Java work, are free. A paid subscription unlocks extra features, such as advanced Spring Boot and database tooling.

This tutorial uses IntelliJ in its screenshots and shortcuts descriptions, but everything works in other IDEs too.

### Creating your first project

1. Open IntelliJ and click **New Project**.
2. Choose **Java** on the left.
3. Give it a name, such as `learn-java`.
4. For **Build system**, choose **IntelliJ** for now. (Later, in Part 2, we'll use Maven and Gradle.)
5. For **JDK**, pick Java 25, or choose **Download JDK…** if you don't have one yet.
6. Tick **Add sample code** and click **Create**.

You'll get a `src` folder with a `Main.java` file. Next to the `main` method there's a green ▶ arrow. Click it and choose **Run**. The output appears in the panel at the bottom.

### Shortcuts worth learning early

| Action | macOS | Windows/Linux |
|---|---|---|
| Search everywhere | Double ⇧ | Double Shift |
| Show quick fixes | ⌥ Enter | Alt+Enter |
| Auto-complete | ⌃ Space | Ctrl+Space |
| Run | ⌃ R | Shift+F10 |
| Reformat code | ⌥ ⌘ L | Ctrl+Alt+L |
| Rename | ⇧ F6 | Shift+F6 |
| Go to definition | ⌘ click | Ctrl+click |

The most useful one is **Alt+Enter** (⌥ Enter on Mac). Whenever something is underlined in red or yellow, press it and IntelliJ suggests a fix.

```warn header="Read quick fixes before accepting them"
Quick fixes are helpful, but they aren't always right. For example, when a library is missing, IntelliJ may offer to "add it to the classpath". In a project that uses Maven or Gradle, that changes only the IDE's settings, not the build file, so the code works in the IDE but fails everywhere else. In [Dependencies and scopes](info:dependencies) you'll learn the right way to add libraries.
```

## Other options

- **Visual Studio Code** with the "Extension Pack for Java" from Microsoft. Lighter than IntelliJ, and good if you already use VS Code for other languages.
- **Eclipse**. An older, free, open-source IDE that is still common in some companies.
- **NetBeans**. Another free IDE, maintained by Apache.

All of them can do everything in this tutorial. If you're unsure, pick IntelliJ.

## Without an IDE

It's worth knowing how to compile and run Java by hand, because it shows what the IDE does for you. Save this as `Hello.java`:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello from the terminal");
    }
}
```

Then, in a terminal in the same folder:

```bash
javac Hello.java   # compiles: creates Hello.class
java Hello         # runs the class
```

For a single file you can even skip the compile step. Java compiles it in memory and runs it:

```bash
java Hello.java
```

That's handy for quick scripts and for following along with this tutorial.

## Summary

- Use an IDE. IntelliJ IDEA is the most common choice for Java.
- Learn **Alt+Enter** for quick fixes, but read what they do before accepting.
- `javac` compiles, `java` runs, and `java File.java` does both for a single file.
