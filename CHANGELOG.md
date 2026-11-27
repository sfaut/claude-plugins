# Changelog

Versions of each plugin, newest first. A plugin is tagged `<plugin>--vX.Y.Z` (for example `github-tickets--v0.2.0`).

## github-release v0.3.0 (2026-11-27)

### 🚀 Launch

We are proud to announce github-release v0.3.0, with a dry run that shows what a publication would do without changing anything. An interrupted publication now resumes at the step it reached, and the introduction of each changelog is a paragraph led by the most important change of the version.

### ✨ New features

- `/github-release:publish vX.Y.Z --dry-run` shows the checks, the dependency updates available, the advisories and the draft changelog, without changing any file, commit, tag or release.
- An interrupted publication is resumed at the step it reached (dependency commit, preparation, push, tag, release), once the maintainer confirms it.
- The 🚀 Launch section is prose led by the most important kind of change: new features first, then breaking changes, security, fixes.
- The settings are described by a JSON Schema, checked by `setup` and `publish`, and pointed to by the file for the editors.

### 🐞 Bug fixes

- The first version, without a previous tag, and a missing changelog file are handled; pre-release tags are stated as not handled.
- A repository without issue statuses no longer gives silent empty statuses: the changelog cites the tickets of the commits only, and says so.

### 📝 Documentation

- A troubleshooting section in the README.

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

## github-tickets v0.4.0 (2026-11-27)

### 🚀 Launch

We are proud to announce github-tickets v0.4.0: the tickets left In progress by an interrupted run are resumed where they stopped, and the settings are described by a JSON Schema.

### ✨ New features

- `/github-tickets:handle` also lists the tickets In progress, asks which ones to resume, and goes on from what the interrupted run left (branch, commits, changes, comment).
- The settings are described by a JSON Schema, checked by `setup` and `handle`, and pointed to by the file for the editors.

### 🐞 Bug fixes

- A repository without issue statuses stops `handle` with an explanation, instead of empty statuses; a ticket with a null status counts as Backlog.

### 📝 Documentation

- A troubleshooting section in the README.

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
