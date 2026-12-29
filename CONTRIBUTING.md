# Contributing

Thanks for helping. Every improvement, however small, makes the tutorial better for the next reader.

## Ways to help

- **Fix mistakes**: typos, wrong output in an example, outdated information. Small fixes can go straight into a pull request.
- **Improve explanations**: if something confused you, it will confuse others. A clearer sentence or a better example is a great contribution.
- **Add tasks**: exercises with solutions are the most valuable part of each article, and many articles still have none.
- **Write new articles**: open an issue first describing the topic and where it fits, so we can agree on scope and avoid duplicate work.
- **Translate**: open an issue to discuss setting up a translation repository.

## Workflow

1. Fork the repository and create a branch.
2. Make your change.
3. Run `python3 tools/build.py` and check your page in the preview (see the README). The build must pass.
4. Run any Java code you added or changed. Every example should compile and produce the output the article shows.
5. Open a pull request with a short description of what you changed and why.

## File format

### Parts and sections

Each part (top-level folder) and each section has an `index.md` whose first line is its title:

```markdown
# Collections
```

A part's `index.md` may also have a short introduction paragraph after the title.

### Articles

An article is a folder named `NN-slug` containing `article.md`. The number sets the order within the section; the slug must be unique across the whole tutorial.

`article.md` starts with the title as a level-1 heading. Use `##` and `###` for headings inside the article.

```markdown
# Variables

Programs work with information...

## Declaring a variable
```

### Tasks

A task is a folder inside the article folder, named `N-task-name`, with two files.

`task.md` starts with metadata, a `---` line, then the task:

```markdown
importance: 5

---

# Swap two values

You have two variables...
```

`importance` goes from 1 to 5 and says how much the task matters for understanding the article.

`solution.md` contains the solution, without a title.

### Links between articles

Link to another article by its slug, with the `info:` prefix:

```markdown
See [Exceptions](info:exceptions) and [the summary](info:exceptions#summary).
```

Don't link with file paths or `.html` names: `info:` links keep working when articles move.

### Code

Use fenced code blocks with a language: `java`, `xml`, `properties`, `yaml`, `bash`, `sql`, `json`, `groovy`, `dockerfile`. Show output in a block without a language, or in a comment after the line:

```java
System.out.println(2 + 3);   // 5
```

### Callouts

For a side note or a warning, use a `smart` or `warn` block, with an optional header:

````markdown
```smart header="Java and JavaScript"
Despite the name, they are completely different languages.
```

```warn
Don't use `double` for money.
```
````

## Writing style

The tutorial is written for **complete beginners**. Keep that reader in mind in every sentence.

- **One idea at a time.** Introduce a concept, show a small example, then explain it. Don't use a concept before the article that introduces it; if you must, link forward to it.
- **Short sentences, plain words.** Prefer "use" to "utilize", "start" to "commence".
- **Examples over prose.** A five-line example usually beats a paragraph. Make examples realistic (orders, users, prices) rather than `foo` and `bar`.
- **Show the output.** Readers should be able to predict and check what each example prints.
- **Explain why, not only how.** Say what problem a feature solves before showing its syntax.
- **Point out traps.** Common mistakes deserve a `warn` callout.
- **End with a summary.** A `## Summary` section with a few bullet points closes each article.
- **Modern Java first.** Teach current idioms (records, `var` where clear, switch expressions, `java.time`, `List.of`). Mention older forms only so readers can recognize them in existing code.
- **Version notes.** If a feature needs a Java version newer than 21, say so where it's introduced.
- **Neutral and timeless.** Avoid "recently", "new" and "currently" unless tied to a version; avoid jokes that age badly.
- **American English spelling**, sentence-case headings, and the Oxford comma.

## Code style for examples

- Follow standard Java conventions: 4-space indentation, braces on the same line, `camelCase` for methods and variables.
- Keep examples as short as possible, but complete enough to run. When an example is a fragment, the surrounding code should be obvious.
- Use the full `public class Main { public static void main(String[] args) ... }` form for complete programs, since that's what readers will see in real projects.

## Code of conduct

Be kind and assume good intent. Review comments are about the text, not the person. Beginners are especially welcome as contributors: if something was hard for you to learn, your perspective is exactly what an article needs.
