# The Clean Coder's Playbook

A practical book about writing software that’s easy to understand, easy to
verify, and inexpensive to change.

**[Read the book online](https://kopsha.github.io/clean-coder-playbook/)** ·
[Browse the manuscript](docs/index.md)

When should you extract a function? When is a simple `switch` enough?
What would give you the confidence to change code you inherited?

The playbook draws on structured programming and Extreme Programming to
explore decisions like these. Each time you encounter a rule, ask what
problem it solves and whether you have that problem in your code.

## Inside the book

- Start with [Principles](docs/principles.md) to see how small decisions,
  like returning early from a function, can make code easier to follow.
- Try [Object Calisthenics](docs/practices/object-calisthenics-summary.md),
  Jeff Bay’s nine exercises in object-oriented design. What happens when
  you limit each method to one level of indentation?
- Compare the [JavaScript and TypeScript](docs/guides/javascript.md) and
  [Python](docs/guides/python.md) guides to see how the same principles
  shape naming, error handling, module boundaries, and tests in each language.

## Work on the book

The chapters live in [`docs/`](docs/) as Markdown files. The `nav` section
of [`mkdocs.yml`](mkdocs.yml) sets the reading order.

To preview the book with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/creating-your-site/#previewing-as-you-write),
run this Docker command from the repository root.

```sh
docker run --rm -p 127.0.0.1:9000:8000 -v "$PWD:/docs" squidfunk/mkdocs-material:9
```

Open [localhost:9000](http://localhost:9000/). The preview reloads as you edit.
If port 9000 is busy, use `127.0.0.1:9001:8000` and open [localhost:9001](http://localhost:9001/).

To build the HTML book in `site/` and check for warnings, run the same
strict build as [GitHub Actions](.github/workflows/pages.yaml).

```sh
docker run --rm -v "$PWD:/docs" squidfunk/mkdocs-material:9 build --strict
```

## Licence

[Creative Commons Attribution 4.0 International](LICENSE)
