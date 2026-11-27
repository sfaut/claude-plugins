# Changelog

Versions of each plugin, newest first. A plugin is tagged `<plugin>--vX.Y.Z` (for example `github-tickets--v0.2.0`).

## github-release v0.1.0 (2026-11-27)

### 🚀 Launch

We are proud to announce github-release v0.1.0: the publication of a version on GitHub, from the update of the dependencies to the executables attached to the release, with settings per project written by questions and answers.

### ✨ New features

- `/github-release:setup` writes `.claude/github-release.yaml`: repository, dependencies by ecosystem, version bump, checks, documentation sections, executables expected from the CI.
- `/github-release:publish vX.Y.Z` checks the tag and the branch, updates the dependencies, runs the checks, writes the changelog, submits it to the maintainer, then commits the preparation, pushes, tags, releases and follows the CI.

## github-tickets v0.2.0 (2026-11-27)

### 🚀 Launch

We are proud to announce github-tickets v0.2.0: settings per project in their own file, and a single command to handle the tickets.

### ✨ New features

- `/github-tickets:setup` writes `.claude/github-tickets.yaml` by questions and answers: repository, languages, signature, commits, checks.
- `/github-tickets:handle [N]` handles the tickets in Todo, or ticket #N only.

### 💥 Breaking changes

- `/github-tickets:tickets` is replaced by `/github-tickets:handle`; the settings move from the project's `CLAUDE.md` to `.claude/github-tickets.yaml`.

### 🗑️ Removed features

- The review of the tickets In review and the `question` label: In review and Done belong to the maintainer.

## github-tickets v0.1.0 (2026-11-26)

### 🚀 Launch

We are proud to announce github-tickets v0.1.0: the GitHub tickets of a repository handled with the native issue statuses (Todo, In progress, In review, Done), in one batch, with numbered questions, signed comments and commits that reference their ticket.
