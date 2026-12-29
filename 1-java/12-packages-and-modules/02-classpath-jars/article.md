# The classpath and JAR files

When you run a Java program, the JVM needs to find the compiled `.class` files for every class the program uses: yours and those of any libraries. The list of places it searches is called the **classpath**.

## Compiling and running by hand

With the folder structure from the [previous article](info:packages):

```bash
javac -d out $(find src -name "*.java")     # compile everything into out/
java -cp out com.example.shop.Application    # run, with out/ on the classpath
```

- `-d out` puts compiled classes into `out/`, in folders matching their packages.
- `-cp out` (classpath) tells the JVM where to look for classes.
- The class to run is given by its **full name**, including the package.

## JAR files

A **JAR** (Java ARchive) is a zip file of compiled classes plus some metadata. Libraries are distributed as JARs, and so are applications.

```bash
jar --create --file shop.jar -C out .
```

A JAR is put on the classpath like a folder. Classpath entries are separated by `:` on macOS/Linux and `;` on Windows:

```bash
java -cp "out:libs/jackson-databind.jar:libs/jackson-core.jar" com.example.shop.Application
```

## Executable JARs

A JAR can name its main class in its **manifest**, so it can be started directly:

```bash
jar --create --file shop.jar --main-class com.example.shop.Application -C out .
java -jar shop.jar
```

Spring Boot builds a special "fat" executable JAR that contains your code **and all its library JARs**, so the entire application is one file you run with `java -jar app.jar`.

## Classpath problems

The most common runtime errors related to the classpath:

- `NoClassDefFoundError`: a class that was available when compiling isn't on the classpath at run time. Usually a missing library.
- `ClassNotFoundException`: code asked for a class by name (for example with `Class.forName`, as frameworks do) and it isn't on the classpath.
- `NoSuchMethodError`: two different versions of a library are mixed, and the one loaded doesn't have the method the code expects.

## You won't do this by hand

Assembling classpaths manually becomes impossible as soon as a project uses a few libraries, each of which depends on others. **Build tools** like Maven and Gradle download libraries and their dependencies, compile your code, run tests and build the JAR. That's covered in Part 2, starting with [Maven basics](info:maven). This is also why an IDE "add to classpath" quick fix is the wrong way to add a library in a Maven or Gradle project: the build tool, not the IDE, owns the classpath.

## Summary

- The classpath is the list of folders and JARs where the JVM looks for classes.
- A JAR is a zip of compiled classes; libraries and applications are shipped as JARs.
- `java -jar app.jar` runs an executable JAR.
- Build tools manage the classpath for you.
