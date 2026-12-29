# java.info

A free, open-source Java tutorial for complete beginners, from the first line of code to a production backend.

It's organized like a textbook, in three parts:

1. **The Java language**: syntax, objects, collections, generics, error handling, functional style, concurrency.
2. **The platform and backend development**: how Java runs, Maven and Gradle, and building web services with Spring Boot, databases, security and tests.
3. **Additional articles**: files and I/O, networking, regular expressions, popular libraries, and how Java has changed over time.

Every article is short, builds on the previous ones, and has runnable examples. Many end with tasks that have solutions.

The structure is modeled on [javascript.info](https://javascript.info) ([source](https://github.com/javascript-tutorial/en.javascript.info)), and if you've contributed there, you'll feel at home.

The content targets **Java 25** (the current long-term support release) and **Spring Boot 4**.

## Repository layout

```
1-java/                         Part 1: the language
  index.md                      part title and introduction
  02-fundamentals/              a section
    index.md                    section title
    03-variables/               an article; its slug is "variables"
      article.md                the article
      1-swap-two-values/        a task
        task.md
        solution.md
2-backend/                      Part 2
3-files-and-io/ … 8-misc/       Part 3: one folder per topic, holding its articles directly
  index.md                      topic title
  01-files/article.md
tools/                          preview builder
```

The numbers in folder names set the order. The part after the number is the article's **slug**, used in links: `[Variables](info:variables)`.

## Previewing locally

You need Python 3.10+.

```bash
pip install -r tools/requirements.txt
python3 tools/build.py
python3 -m http.server -d build
```

Then open http://localhost:8000. The build fails if two articles share a slug or an `info:` link points to an article that doesn't exist.

## Publishing

The site is built and deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`. Pull requests run the same build as a check, so a broken `info:` link or a duplicate slug blocks the merge.

## Contributing

Fixes and new articles are very welcome, from typo fixes to whole sections. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first: it explains the file format and the writing style.

## License

See [LICENSE.md](LICENSE.md).
