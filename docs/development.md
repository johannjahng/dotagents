# Tooling

<tooling goes here>

# Code Style Guidelines

- Do not add unnecessary comments to code; follow the Linux kernel's habit.
  Explain what a change does and why in the commit message, not in comments.
  Comment only where the code truly needs it, e.g. an odd-looking workaround
  that someone could break while refactoring without knowing why it is there.

<other code style guidelines go here>

## Logging

Keep each log line short and compact — a label, not a sentence.

- Start every message with a **lowercase** first character and do not end it
  with a period. Prefer `device not responding` over
  `The device was not responding.`.
- Exception: leave the first word as written when it is an acronym (`GPIO`,
  `UART`, `I2C`, `SPI`), an identifier, or a brand or proper noun (`Linux`).
  These keep their original casing.

<other logging conventions go here>

# Build and Test Commands

<build and test commands go here>

# Testing Instructions

<testing instructions go here>

# Workflow

- Make file changes only in a git worktree of your own, never in the main
  checkout: more than one AI session may be working in this file system at once,
  and edits to a shared checkout collide. Create one with
  `git worktree add .agents/worktrees/<branch> -b <branch> origin/main`, work
  and commit there, and remove it with `git worktree remove` once the branch is
  merged.
- Never commit directly to the default branch; create a feature branch (see "Branches"
  below).
- Commit messages follow the Conventional Commits types (`feat`, `fix`, `docs`,
  `chore`, `refactor`, …). See
  [Git commit message](https://github.com/joelparkerhenderson/git-commit-message)
  and [How to Write a Git Commit Message](https://cbea.ms/git-commit/). Verbs
  are not strictly limited.
- The repository's first commit is an empty `chore: add placeholder` commit on
  the default branch. Keep it empty and never rewrite it; branches start from it or from
  later commits of the default branch.
- Run the formatters before committing — `uvx rumdl fmt .` for Markdown.

<other workflow contents go here>

## Branches

- A branch name must not contain a forward slash, since the slash already
  separates the remote name from the branch name (e.g. `origin/main`).
- Name feature branches `<type>-<description>`, where `<type>` is the
  Conventional Commits type (`feat`, `fix`, `docs`, `chore`, `refactor`, …).
  E.g. `docs-readme`.
- If the branches will be used as pull request branches, prefix them with `pr-`,
  marks them as pull-request branches, so any not deleted after
  merging are easy to identify and clean up manually. E.g. `pr-feat-flash-skip`,
  `pr-fix-crash-on-boot`.

<other branch conventions go here>

## Pull Requests

- When opening a pull request, when a Jira ticket ID is given, start the title with the ID followed by a
  short summary, e.g. `FW-1000 Add WROVER support` (the form Jira's and GitLab's
  own docs use). For multiple tickets, list them space-separated
  (`FW-1000 FW-1001 Description`) — though a single PR that spans more than one
  ticket is usually a smell, so prefer one ticket per PR and split when you can.
- The title uses this form, not the Conventional Commits format; commit messages
  still follow Conventional Commits.
- Request reviews from the code owners listed in `CODEOWNERS`. Exclude
  yourself if you are the author.

<other pull request conventions go here>
