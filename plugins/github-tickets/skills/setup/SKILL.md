---
name: setup
description: Creates or completes the settings of the github-tickets plugin for the current project (.claude/github-tickets.yaml) - repository, languages, signature, commits, checks - by detecting them, then asking the maintainer numbered closed questions. Use it before the first /github-tickets:handle, or when handle reports a missing setting.
---

# Set up github-tickets

Writes the settings that `/github-tickets:handle` reads, by questions and answers with the maintainer.

## Files

| File | Written by | Role |
|---|---|---|
| `.claude/github-tickets.yaml` | `setup` | settings of the project for `/github-tickets:handle`; committed with the project |

`setup` writes no other file. It reads, without changing them: `.claude/github-release.yaml` (settings of the sibling plugin github-release, if present), the project's `CLAUDE.md` and its manifests.

## Steps

1. **Existing file**: if `.claude/github-tickets.yaml` exists, read it. A `version` above 1 comes from a newer plugin: stop and ask the maintainer to update it (`claude plugin update github-tickets@sfaut-plugins`). Otherwise only ask for the missing keys, then write `version: 1`. Never change a key already set unless the maintainer asks.
2. **Detection**, to propose defaults:
   - repository: `gh repo view --json nameWithOwner --jq .nameWithOwner`;
   - languages: those stated by the project's `CLAUDE.md`; else `languages` of `.claude/github-release.yaml`;
   - stack: `Cargo.toml`, `package.json` (and those of subfolders such as `web/`), `composer.json`, `pyproject.toml`, `go.mod`…;
   - checks: the `checks` of `.claude/github-release.yaml` when present (without the services and the build, which are for a release), else those the project's `CLAUDE.md` asks before a commit, else the usual commands of the stack (`cargo fmt`, `cargo clippy --all-targets`, `cargo test`, `npm run lint`, `npm run test`, `composer test`…);
   - commits and branches: the rules of the project's `CLAUDE.md`.
3. **Questions**: ask them all at once, numbered, closed (yes / no, or lettered choices (a), (b)…), each with its detected default. Example: "3. Checks before each commit: `cargo fmt`, `cargo clippy --all-targets`, `cargo test`. Keep them?"
4. **Write** the file with the answers, in the format below, keys in this order, each with its comment, then check it against the JSON Schema of the plugin, `schemas/github-tickets.schema.json` (two folders above this skill): every required key, the types, no unknown key.
5. Tell the maintainer the file written and that it is to be committed with the project.

## Format

The format is described by the JSON Schema `schemas/github-tickets.schema.json` of the plugin, also published at https://raw.githubusercontent.com/sfaut/claude-plugins/master/plugins/github-tickets/schemas/github-tickets.schema.json: the first line of the file points to it, for the editors.

The commands of these settings (`checks`) are run as they are by `/github-tickets:handle`: they are code of the project, to review like a script before committing them. `setup` only writes commands the maintainer confirmed.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/sfaut/claude-plugins/master/plugins/github-tickets/schemas/github-tickets.schema.json
# Settings of the github-tickets plugin, written by /github-tickets:setup.
# Read by /github-tickets:handle. Commit this file with the project.
version: 1                          # version of this format
repository: owner/name              # GitHub repository of the tickets
languages:
  github: en                        # language of the comments posted on the tickets
  summary: en                       # language of the questions and the summary for the maintainer
signature: "— Claude Code {model}, for @{owner}"   # last line of each comment
commits:
  allowed: true                     # false: the changes stay in the working tree
  branch: true                      # true: one local branch per ticket, merged with --no-ff
  reference: "Refs #{number}"       # line added to the body of each commit message
checks:                             # run before each commit; only exit code 0 passes
  - cargo fmt
  - run: npm run lint
    cwd: web                        # folder to run the command from, the root of the project by default
```

`{model}`, `{owner}` and `{number}` are replaced when used: the model name (for example "Opus 5.5"), the owner of the repository, the number of the ticket.
