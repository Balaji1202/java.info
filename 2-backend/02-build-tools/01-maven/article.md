# Maven basics

Real projects depend on libraries, which depend on other libraries. They need compiling, testing and packaging in a repeatable way, on every developer's machine and on build servers. A **build tool** does all of that. Java has two main ones: **Maven** and **Gradle**. This article covers Maven, which is the more common of the two in backend projects.

## What Maven does

- **Downloads dependencies** (libraries) and their dependencies, from a central repository called **Maven Central**.
- **Compiles** your code and tests.
- **Runs tests.**
- **Packages** the result, usually as a JAR.
- Does all of this from one file, `pom.xml`, so everyone builds the project the same way.

## Standard project layout

Maven expects files in fixed places. This convention means any Java developer can find their way around any Maven project:

```
my-app/
├── pom.xml                      the build file
├── src/
│   ├── main/
│   │   ├── java/                application code
│   │   │   └── com/example/app/App.java
│   │   └── resources/           config files, SQL migrations, templates
│   │       └── application.properties
│   └── test/
│       ├── java/                tests
│       └── resources/           test-only files
└── target/                      build output (created by Maven; don't commit it)
```

## The lifecycle

Maven builds in **phases**. Running a phase runs all earlier phases first:

| Phase | Does |
|---|---|
| `validate` | checks the project is correct |
| `compile` | compiles `src/main/java` |
| `test` | compiles and runs tests |
| `package` | builds the JAR in `target/` |
| `verify` | runs extra checks, such as integration tests |
| `install` | copies the JAR into your local repository (`~/.m2`) for other local projects |

Common commands:

```bash
mvn compile           # just compile
mvn test              # compile and run tests
mvn package           # compile, test, and build the JAR
mvn clean package     # delete target/ first, then build from scratch
mvn package -DskipTests   # build without running tests (use sparingly)
```

`clean` is a separate step that deletes `target/`. When a build behaves strangely, `mvn clean` is often the first thing to try.

## Plugins

Every phase's work is done by a **plugin**. The compiler plugin compiles, the Surefire plugin runs tests, the JAR plugin packages. Spring Boot adds its own plugin, which builds an executable JAR and lets you start the app:

```bash
mvn spring-boot:run
```

## Where libraries are stored

Downloaded libraries are cached in `~/.m2/repository` on your machine, so each version is downloaded only once and shared by all your projects.

## In the IDE

IntelliJ reads `pom.xml` and sets up the project from it. When you change `pom.xml`, click the **Load Maven Changes** button that appears (or the refresh icon in the Maven tool window). The Maven tool window also lets you run lifecycle phases with a double-click.

```warn
The build file is the source of truth. If IntelliJ and `mvn` on the command line disagree, `mvn` is right, and the IDE needs to reload the project.
```

## Summary

- Maven manages dependencies, compiles, tests and packages, driven by `pom.xml`.
- Code goes in `src/main/java`, tests in `src/test/java`, resources in `src/main/resources`.
- `mvn clean package` builds the JAR in `target/`; `mvn test` runs tests.
- Downloaded libraries are cached in `~/.m2`.
