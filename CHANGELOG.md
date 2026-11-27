# Changelog

Versions of each plugin, newest first. A plugin is tagged `<plugin>--vX.Y.Z` (for example `github-tickets--v0.2.0`).

## github-release v0.2.0 (2026-11-27)

### 🚀 Launch

We are proud to announce github-release v0.2.0: the tickets of the changelog read with their status and their type, a publication started only by its command, and settings aligned with github-tickets.

### 💥 Breaking changes

- `changelog.language` of `.claude/github-release.yaml` becomes `languages.changelog`, beside `languages.summary` (language of the submission and the reports); `/github-release:setup` completes an existing file.

### 🐞 Bug fixes

- The changelog reads the status and the type of the tickets through the REST API: `gh issue list` gives neither.
- `/github-release:publish` only starts on its command: Claude no longer runs it by itself.

### ⚙️ Internal improvements

- A `version` of the settings newer than the plugin stops `publish` and `setup`, which ask for an update of the plugin.
- Checks judged on their exit code and the whole summary of their log; `gh` called by its full path when missing from the `PATH` on Windows.

### 📝 Documentation

- The commands of the settings are code of the project, to review like a script; the `workflow` scope of `gh` is only needed when a release touches the workflows.

## github-release v0.1.0 (2026-11-27)

### 🚀 Launch

We are proud to announce github-release v0.1.0: the publication of a version on GitHub, from the update of the dependencies to the executables attached to the release, with settings per project written by questions and answers.

### ✨ New features

- `/github-release:setup` writes `.claude/github-release.yaml`: repository, dependencies by ecosystem, version bump, checks, documentation sections, executables expected from the CI.
- `/github-release:publish vX.Y.Z` checks the tag and the branch, updates the dependencies, runs the checks, writes the changelog, submits it to the maintainer, then commits the preparation, pushes, tags, releases and follows the CI.

## github-tickets v0.3.0 (2026-11-27)

### 🚀 Launch

We are proud to announce github-tickets v0.3.0: tickets handled only on command, and settings aligned with github-release.

### 🐞 Bug fixes

- `/github-tickets:handle` only starts on its command: Claude no longer runs it by itself.

### ⚙️ Internal improvements

- A `version` of the settings newer than the plugin stops `handle` and `setup`, which ask for an update of the plugin.
- Checks judged on their exit code and the whole summary of their log; questions asked in the `languages.summary` language.

### 📝 Documentation

- The commands of the settings are code of the project, to review like a script.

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
