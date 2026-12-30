# Keep learning

You've reached the end of the tutorial. You can write Java with records, collections, streams and virtual threads, build a Spring Boot service with a database, security and tests, package it in a container, and run it with CI. That's a real foundation, and the kind of work Java developers do every day. It's also a starting point: most of what makes someone good at this is learned by building things and reading other people's code.

This page is about what to do next, on your own and in the sibling tutorials.

## The loop

What this tutorial did can be described as one loop, and you can keep running it without it:

1. **Read** how something works: an article, the official documentation, a library's source code.
2. **Build** a small program that uses the idea, and run it.
3. **Break it** on purpose: pass bad input, stop the database, send two requests at once, and watch what happens.
4. **Write down** what you learned, in a sentence or two, with a link to the code.

Reading alone fades within weeks. Building without reading reinvents old mistakes. Breaking things is how you find out what your code really does. And notes give you something to come back to, and something to show in an interview later.

## Build more projects

[The project](info:project-plan) in Part 2 is the most useful thing in this tutorial, because it put every piece together. Build another one, from an empty folder, without copying the first. Ideas, each a few weekends:

- A **library or book-club service**: members, books, loans with due dates, and a scheduled job that sends reminders ([Scheduled and asynchronous tasks](info:scheduling-async)).
- A **small expense tracker for a team**: users, groups, expenses split between members, and a monthly summary. Use `BigDecimal` for money ([Numbers](info:numbers)).
- An **event-driven order flow**: an order service that publishes events and a separate worker that consumes them ([Messaging with Kafka](info:messaging)).
- A **link checker** that fetches many URLs at once with virtual threads, with timeouts and retries ([Virtual threads](info:virtual-threads), [Resilience](info:resilience)).

Rules that make these worth the time:

- **Keep them small.** One clear idea per project, finished, beats a big one abandoned halfway.
- **Write tests from the start**, including one with [Testcontainers](info:testcontainers) against a real database.
- **Ship it.** A `Dockerfile`, a Compose file and a CI pipeline, as in [Shipping it](info:project-ship). A project that runs with one command is one other people can try.
- **Put it on GitHub with a short README**: what it does, how to run it, and one design decision you made and why.

## Read the documentation and the source

This tutorial is a path through a large ecosystem. When you need more depth, go to the primary sources, as described in [Manuals and specifications](info:manuals):

- The **Java API documentation** for any class you use. Read the class description at the top, not only the method list; it usually explains the traps.
- The **JEPs** (JDK Enhancement Proposals) at openjdk.org, for why a language feature exists and what alternatives were rejected. Every feature since Java 9 has one.
- The **Spring Boot and Spring Framework reference documentation** at spring.io, and the short getting-started guides there.
- **Source code.** Your IDE can jump into any JDK or library class. Reading how `ArrayList`, `HashMap` or a Spring annotation actually works is one of the fastest ways to get better.

Java gets a new version every six months. Skim the release notes of each one, and try the features that affect code you write. [Java versions and what changed](info:java-versions) shows what earlier versions added.

## Try the deep dives you skipped

Articles marked **Deep dive** were optional. Now is a good time for some of them, especially:

- [Compiler, bytecode and the JVM](info:jvm), [Memory: stack and heap](info:memory) and [JIT compilation and performance](info:jit), for when a service is slow or runs out of memory.
- [How collections work inside](info:collections-internals), for choosing the right collection with confidence.
- [Reactive programming and WebFlux](info:reactive), so you can read reactive code when you meet it.

## Contribute to open source

The libraries you used here, Spring, Jackson, Hibernate, Testcontainers and the JDK itself, are open source. Contributing is a good way to learn how real projects are run, because maintainers review your work.

Good first contributions:

- **Documentation.** If something confused you, fix the docs.
- **Reproducing bugs.** Take an open issue, write a minimal program that shows the bug, and post it.
- **Tests** for edge cases.
- **Small fixes**, once you know the project's process.

Pick a project you actually use, read its contribution guide, and start small. Small, well-described changes get reviewed; big unannounced ones don't.

## Where to go next

java.info is the first step of a path toward building complete systems with AI in them. [The path](https://balaji1202.github.io/productengineering.info/the-path.html) describes the whole route. The next steps are in the sibling tutorials:

- **[systemsengineering.info](https://balaji1202.github.io/systemsengineering.info/)** is the next step. It goes under the request: SQL and database internals, operating systems and networks, caching and queues, then distributed systems in production and system design. It builds directly on Part 2 of this tutorial, and its examples are in Java.
- **[aiengineering.info](https://balaji1202.github.io/aiengineering.info/)** comes after that: building language models into real software, with tools, retrieval and agents, and then running agents reliably in production.
- **[productengineering.info](https://balaji1202.github.io/productengineering.info/)** closes the path: deciding what software and what AI is worth building for a business, and owning the outcome after launch.
- **[codingwithagents.info](https://balaji1202.github.io/codingwithagents.info/)** is about working with AI coding agents, whenever that's useful to you.
- **[career.info](https://balaji1202.github.io/career.info/)** is for when you're ready to turn these skills into a job: a portfolio of your projects, interviews, and offers.

And this tutorial stays useful as a reference. The articles are short enough to re-read the week you need them.

## Summary

- Keep running the loop: read, build, break it on purpose, write down what you learned.
- Build another project from scratch, with tests, a container and CI, and publish it.
- Go to primary sources: the Java API docs, JEPs, the Spring reference documentation and the source code.
- Read the deep dives you skipped, starting with the JVM, memory and collections internals.
- Contribute to the open-source libraries you use, starting with docs, bug reproductions and tests.
- Continue with systemsengineering.info, then aiengineering.info and productengineering.info, and career.info when you're ready to move.
