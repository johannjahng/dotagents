# Development

For Python code, also follow [Python Development](development-python.md), which
adds the rules for Python projects to the ones here.

<!-- TODO: add the development information that fits none of the sections
below, such as links to the documents for the other languages the project
uses, and remove the Python Development link if the project has no Python
code. -->

## Tooling

<!-- TODO: list the tools and versions needed to work on the project. -->

## Build and Test Commands

<!-- TODO: list the commands to build, test, and lint the project. -->

## Testing Instructions

<!-- TODO: describe how tests are organized and when to add them. -->

## Security Considerations

<!-- TODO: describe the security considerations to keep in mind. -->

## Code Style

- Do not add unnecessary comments; follow the Linux kernel's practice. Explain
  what a change does and why in the commit message, not in comments. Comment
  only where the code truly needs it, such as an odd-looking workaround that
  someone could break while refactoring without knowing why it is there.

<!-- TODO: add other code style guidelines. -->

### Logging

Keep each log message short: a label, not a sentence.

- Start every message with a lowercase letter and do not end it with a period.
  Write `device not responding`, not `The device was not responding.`
- Exception: keep the original casing of a first word that is an acronym
  (`GPIO`, `UART`, `I2C`, `SPI`), an identifier, or a proper noun such as a
  brand name (`Linux`).

<!-- TODO: add other logging conventions. -->

## Workflow

- Make changes only in a git worktree of your own, never in the main checkout.
  Several AI sessions may work in the same file system at once, and their edits
  to a shared checkout would collide. Create a worktree with
  `git worktree add .agents/worktrees/<branch> -b <branch> origin/main`, work
  and commit there, and remove it with `git worktree remove` once the branch is
  merged. The repository's `.gitignore` excludes `/.agents/worktrees/`, so
  worktrees never show up as untracked files; keep that entry.
- Never commit directly to the default branch; create a feature branch instead
  (see [Branches](#branches)).
- Run the formatters before committing: `uvx rumdl@<version> fmt .` for
  Markdown, then `uvx rumdl@<version> check .` for what it cannot fix itself.
  rumdl uses its default rules unless the repository root contains a
  configuration file (`.rumdl.toml`, `rumdl.toml`, or a `[tool.rumdl]` section
  in `pyproject.toml`); add one to customize the rules.
- Pin rumdl to one version when the project starts: take its latest release at
  that time and write it in place of `<version>` in every rumdl command of this
  document, such as `uvx rumdl@0.3.10 fmt .`. A new version can format the same
  files differently, so that an unpinned run would reformat files nobody
  changed. Bump the version only on purpose, in a commit of its own that also
  holds the reformatted files.
- Run formatters only over the files this repository owns, never over vendored
  code such as Git submodules or third-party directories. Exclude those paths
  in the formatter's configuration, such as `exclude` in `.rumdl.toml`, so
  that a plain run leaves them alone.

<!-- TODO: add other workflow rules. -->

### Commits

- Write commit messages in the Conventional Commits format, using types such
  as `feat`, `fix`, `docs`, `chore`, and `refactor`. Other types are allowed
  when none of these fits. For guidance on writing good messages, see
  [Git commit message](https://github.com/joelparkerhenderson/git-commit-message)
  and [How to Write a Git Commit Message](https://cbea.ms/git-commit/).
- The first commit of the repository is an empty `chore: add placeholder`
  commit on the default branch. Keep it empty and never rewrite it. Every
  branch starts from it or from a later commit on the default branch.

### Branches

- Do not use a forward slash in a branch name; the slash already separates the
  remote name from the branch name, as in `origin/main`.
- Name feature branches `<type>-<description>`, where `<type>` is a
  Conventional Commits type, for example `docs-readme`.
- Prefix branches that are meant for pull requests with `pr-`, for example
  `pr-feat-flash-skip` or `pr-fix-crash-on-boot`. The prefix makes it easy to
  find and delete pull request branches that were left behind after merging.

<!-- TODO: add other branch conventions. -->

### Pull Requests

- If the pull request belongs to a ticket in an issue tracker such as Jira,
  start the title with the ticket ID followed by a short summary, for example
  `FW-1000 Add WROVER support`, so that the tracker can link the pull request
  to the ticket. Separate multiple IDs with spaces, as in
  `FW-1000 FW-1001 Add WROVER support`, but a pull request that spans several
  tickets is usually a sign that it should be split; prefer one ticket per pull
  request.
- Pull request titles do not use the Conventional Commits format; the commit
  messages inside the pull request still do.
- Request reviews from the code owners listed in `CODEOWNERS`, excluding
  yourself if you are the author.

<!-- TODO: add other pull request conventions. -->

### Releases

- Put the changelog in the release itself, such as a GitHub release, so that
  whoever downloads a version reads what changed in it on the same page.
- List the changes since the previous release, grouped by kind, such as
  Fixed, Added, Changed, and Documentation. Describe each change by what it
  means for the people who use the project, not by its commits, and link the
  pull request it came in.
- End the notes with a link that compares the previous release with this one,
  such as `https://github.com/<owner>/<repo>/compare/v1.0.1...v1.0.2`.
- Attach what the release ships, such as built programs, and say which
  systems each file is for.

<!-- TODO: add other release conventions. -->

[Back to the README](../README.md)
