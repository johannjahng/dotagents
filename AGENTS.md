# Agent Instructions

Read [`docs/development.md`](docs/development.md) before you change anything.
It describes the tooling, how to build and test, and the conventions for code,
commits, branches, and pull requests.

## Project Overview

<!-- TODO: describe what the project does and who it is for. -->

## File Structure

<!-- TODO: describe the layout of the repository. -->

### What Not to Touch

- Do not edit vendored code, such as Git submodules and third-party
  directories. Change it upstream and update the pinned version instead.

<!-- TODO: list other files and directories that must not be changed. -->

## Design Rules

The agreed design rules live in `docs/design-rules.md`. Follow them, and do not
change them without asking.

## Documentation

`README.md` is the entry point. Keep it brief so that readers see at a glance
what the project is for. Besides a short description, include only what helps
with that: the project's logo, badges such as the build status, and a
screenshot if the program has a graphical interface.

Put everything else in documents under `docs/`:

- `docs/development.md`: the development environment, how to build and test,
  and the conventions to follow.
- `docs/usage.md`: how to use the project.
- `docs/design-rules.md`: the agreed design rules.
- Any other subject gets a document of its own, such as `docs/wiring.md` or
  `docs/configuration.md`.

`README.md` is also the index of these documents. It holds a table with one row
per document, which links to the document and says in one line what it covers.
Update the table whenever a document is added, renamed, or removed.

End every document under `docs/` with a link back to the README:

```markdown
[Back to the README](../README.md)
```

<!-- TODO: add other documentation guidelines. -->
