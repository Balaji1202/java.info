# Installing Java

To write and run Java programs you need the **JDK**, the Java Development Kit. It contains:

- `javac`, the compiler that turns your `.java` files into bytecode,
- `java`, the launcher that starts the JVM and runs your program,
- the standard library, thousands of ready-made classes for text, math, files, networking and more,
- extra tools such as `jshell`, `jar` and `javadoc`.

## JDK, JRE, JVM: what's the difference?

You'll see these three abbreviations everywhere:

| Name | What it is |
|---|---|
| **JVM** (Java Virtual Machine) | The engine that runs bytecode. |
| **JRE** (Java Runtime Environment) | JVM plus the standard library: enough to *run* Java programs. |
| **JDK** (Java Development Kit) | JRE plus the compiler and tools: what you need to *write* Java programs. |

As a developer you always install the **JDK**.

## Which JDK?

Java is open source, and several companies publish free builds of the same OpenJDK code. They behave the same for learning purposes. Popular choices:

- **Eclipse Temurin** (from the Adoptium project). A safe default.
- **Oracle OpenJDK** builds.
- **Amazon Corretto**, **Azul Zulu**, **Microsoft Build of OpenJDK**.

Pick the latest **LTS** version, which is **Java 25**.

## Installing

### The easiest way: let your IDE do it

If you install IntelliJ IDEA (see the [next article](info:ide)), it can download a JDK for you. When you create a new project, open the **JDK** dropdown and choose **Download JDK…**, then pick version 25 and a vendor such as Temurin. That's all.

### macOS

With [Homebrew](https://brew.sh):

```bash
brew install --cask temurin@25
```

Or download the `.pkg` installer from adoptium.net and double-click it.

### Windows

Download the `.msi` installer for Temurin 25 from adoptium.net. During installation, enable the options **Set JAVA_HOME variable** and **Add to PATH**.

Or, with the built-in package manager:

```bash
winget install EclipseAdoptium.Temurin.25.JDK
```

### Linux

Most distributions package OpenJDK. On Ubuntu or Debian:

```bash
sudo apt install openjdk-25-jdk
```

### SDKMAN (any Unix-like system)

[SDKMAN](https://sdkman.io) lets you install several Java versions side by side and switch between them, which becomes handy once you work on multiple projects:

```bash
sdk install java 25-tem
sdk use java 25-tem
```

## Checking that it works

Open a terminal (Terminal on macOS, PowerShell on Windows) and type:

```bash
java -version
javac -version
```

You should see something like:

```
openjdk version "25" 2025-09-16 LTS
javac 25
```

If you get "command not found", the JDK's `bin` folder isn't on your `PATH`. Reopen the terminal first (installers change `PATH` only for new windows). If it still fails, reinstall and make sure the PATH option is ticked.

## JAVA_HOME

Many tools, such as Maven and Gradle, look for an environment variable called `JAVA_HOME` that points to the JDK folder. Installers usually set it. You can check:

```bash
echo $JAVA_HOME        # macOS / Linux
echo %JAVA_HOME%       # Windows cmd
```

If it's empty and a tool complains, set it to the JDK's install folder (the one that contains `bin`).

## Trying Java instantly: jshell

The JDK ships with **jshell**, an interactive prompt where you can type Java and see results immediately. It's perfect for experiments:

```
$ jshell
jshell> 2 + 3
$1 ==> 5

jshell> "hello".toUpperCase()
$2 ==> "HELLO"

jshell> /exit
```

Whenever this tutorial shows a short snippet, you can paste it into jshell to try it.

## Summary

- Install a **JDK**, version 25 (LTS). Temurin is a good default.
- Check it with `java -version` and `javac -version`.
- Use `jshell` to try small pieces of code.
