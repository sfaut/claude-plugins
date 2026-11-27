---
name: setup
description: Creates or completes the settings of the github-release plugin for the current project (.claude/github-release.yaml) - repository, languages, dependencies, version bump, checks, documentation sections, executables expected from the CI - by detecting them, then asking the maintainer numbered closed questions. Use it before the first /github-release:publish, or when publish reports a missing setting.
---

# Set up github-release

Writes the settings that `/github-release:publish` reads, by questions and answers with the maintainer.

## Files

| File | Written by | Role |
|---|---|---|
| `.claude/github-release.yaml` | `setup` | settings of the project for `/github-release:publish`; committed with the project |

`setup` writes no other file. It reads, without changing them: `.claude/github-tickets.yaml` (settings of the sibling plugin github-tickets, if present), the project's `CLAUDE.md`, its manifests, `compose.yaml`, the workflows of `.github/workflows/` and the last release (`gh release view`).

## Steps

1. **Existing file**: if `.claude/github-release.yaml` exists, read it. A `version` above 1 comes from a newer plugin: stop and ask the maintainer to update it (`claude plugin update github-release@sfaut-plugins`). Otherwise only ask for the missing keys, then write `version: 1`. Never change a key already set unless the maintainer asks.
2. **Detection**, to propose defaults:
   - repository and main branch: `gh repo view --json nameWithOwner,defaultBranchRef`; project name: the repository name, capitalised, or the one the `README.md` uses;
   - languages: the language of the entries of an existing changelog for `changelog`; those stated by the project's `CLAUDE.md`, else `languages` of `.claude/github-tickets.yaml`, for `summary`;
   - changelog: an existing `CHANGELOG.md` (root or `docs/`);
   - ecosystems: `Cargo.toml` (cargo), `package.json` (npm, in each folder holding one), `composer.json` (composer), `pyproject.toml`…, with their usual commands (`cargo update --verbose` / `cargo update`, `npm outdated` / `npm install` / `npm audit`, `composer outdated` / `composer update` / `composer audit`); dependencies pinned to an exact version (`=0.64.0`, `"1.2.3"`), with the reason given by a comment or the documentation;
   - version bump: the files carrying the version of the project (`[workspace.package]` or `[package]` of `Cargo.toml`, `package.json`, `composer.json` has none), with the lock files that follow, and any separate workspace that uses the project by path (for example `examples/*/Cargo.toml`, each with its own `Cargo.lock`);
   - services: `compose.yaml` or `docker-compose.yaml` → `docker compose up --detach --wait`;
   - checks: the `checks` of `.claude/github-tickets.yaml` when present, completed with the tests that need the services and the build; else those of the project's `CLAUDE.md`;
   - documentation: sections of the developer guide titled like "Held-back dependencies", "Known advisories", "Workarounds", and a folder of upstream ticket drafts (`docs/upstream/`…);
   - CI: the workflow triggered by `release`, and the names of the files it attaches to the release (from its upload step, and from the assets of the last release).
3. **Questions**: ask them all at once, numbered, closed (yes / no, or lettered choices (a), (b)…), each with its detected default. Example: "5. Executables expected on the release: `app-{tag}-windows-x86_64.exe`, `app-{tag}-linux-x86_64`. Keep them?"
4. **Write** the file with the answers, in the format below, keys in this order, each with its comment, then check it against the JSON Schema of the plugin, `schemas/github-release.schema.json` (two folders above this skill): every required key, the types, no unknown key.
5. Tell the maintainer the file written and that it is to be committed with the project.

## Format

The format is described by the JSON Schema `schemas/github-release.schema.json` of the plugin, also published at https://raw.githubusercontent.com/sfaut/claude-plugins/master/plugins/github-release/schemas/github-release.schema.json: the first line of the file points to it, for the editors.

The commands of these settings (`outdated`, `update`, `audit`, `version_bump`, `services`, `checks`) are run as they are by `/github-release:publish`: they are code of the project, to review like a script before committing them. `setup` only writes commands the maintainer confirmed.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/sfaut/claude-plugins/master/plugins/github-release/schemas/github-release.schema.json
# Settings of the github-release plugin, written by /github-release:setup.
# Read by /github-release:publish. Commit this file with the project.
version: 1                          # version of this format
project: Name                       # name in the changelog announcement and the tag message
repository: owner/name              # GitHub repository of the releases
branch: master                      # main branch, the one released
languages:
  changelog: en                     # language of the changelog and the release notes
  summary: en                       # language of the submission and the reports for the maintainer
changelog:
  file: CHANGELOG.md                # newest version first
dependencies:                       # one entry per ecosystem and folder
  - ecosystem: cargo
    cwd: .                          # folder to run the commands from, the root of the project by default
    outdated: cargo update --verbose
    update: cargo update
    audit: ""                       # empty: no audit for this ecosystem
    manifests: [Cargo.toml]         # constraints to raise, major versions included
    pinned:                         # exact versions kept while their reason holds
      - { name: some-crate, reason: "..." }
version_bump:                       # how the version of the project is raised
  - run: "npm version {version} --no-git-tag-version"
    cwd: web
  - file: Cargo.toml                # file edited by hand, then its lock updated
    key: workspace.package.version
    then: cargo update --workspace
  - each: "examples/*/Cargo.toml"   # separate workspaces using the project by path
    run: "cargo update --workspace --manifest-path {path}"
services: docker compose up --detach --wait   # empty: none
checks:                             # all run before anything is pushed; only exit code 0 passes
  - cargo fmt
  - run: npm run build
    cwd: web
docs:                               # "file#section", empty to skip
  held_back: "docs/DEVELOPER.md#Held-back dependencies"
  advisories: "docs/DEVELOPER.md#Known advisories"
  workarounds: ["docs/DEVELOPER.md#Workarounds"]
  upstream_drafts: docs/upstream    # ticket drafts reproducing the bugs worked around
ci:
  skip_push: true                   # "[skip ci]" in the preparation commit: only the release runs the CI
  artifacts:                        # files the CI must attach to the release
    - "app-{tag}-linux-x86_64"
```

`{version}`, `{tag}` and `{path}` are replaced when used: the version (X.Y.Z), the tag (vX.Y.Z), the path matched by `each`.
