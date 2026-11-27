# github-release

Publishes a version on GitHub from a local Claude Code session: dependencies updated and checked, changelog approved by the maintainer, tag, release, and its CI followed until the executables are attached.

## Commands

| Command | What it does |
|---|---|
| `/github-release:setup` | creates or completes the settings of the project, by questions and answers |
| `/github-release:publish vX.Y.Z` | publishes version X.Y.Z |
| `/github-release:publish vX.Y.Z --dry-run` | shows what the publication would do (checks, dependencies available, advisories, draft changelog), without changing anything |

`publish` only starts on this command: Claude never runs it by itself.

Run again after an interruption, `publish` finds the step reached (commits, tag, release) and, once the maintainer confirms it, resumes from there.

## Who does what

| Step | Who | Action |
|---|---|---|
| 1 | the maintainer | gives the tag |
| 2 | `publish` | checks the tag, the working tree and the main branch against GitHub |
| 3 | `publish` | updates the dependencies, runs every check, keeps the held-back dependencies, the known advisories and the workarounds up to date, commits "Update the dependencies" |
| 4 | `publish` | writes the changelog: an introduction led by the most important change, sections by icon, tickets cited with their link and sorted by type |
| 5 | `publish` → the maintainer | submits the changelog, the commits, the held-back dependencies, the advisories, the workarounds and the branches to delete; nothing is pushed without approval |
| 6 | `publish` | commits "Prepare version X.Y.Z": changelog, version raised in the manifests and lock files |
| 7–8 | `publish` | pushes the branch, then the annotated tag, creates the release |
| 9 | `publish` | follows the CI until the expected executables are attached |
| 10 | `publish` | deletes the merged branches approved at step 5 |

## Files written in the project

| File | Written by | Read by | Role |
|---|---|---|---|
| `.claude/github-release.yaml` | `/github-release:setup` | `/github-release:publish` | settings of the project: repository, languages, ecosystems, version bump, checks, documentation sections, executables expected |
| the changelog, the manifests and lock files, the documentation sections | `/github-release:publish` | the users, the project | content of the version |

Commit `.claude/github-release.yaml` with the project. `setup` also reads `.claude/github-tickets.yaml`, the settings of the sibling plugin github-tickets, to propose the same languages and checks; it never writes it.

The commands of the settings (`outdated`, `update`, `audit`, `version_bump`, `services`, `checks`) are run as they are by `publish`: they are code of the project, to review like a script before committing them.

Its format is described by the JSON Schema [`schemas/github-release.schema.json`](schemas/github-release.schema.json), which the file points to on its first line, for the editors.

## Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`), authenticated with the `repo` scope, and the `workflow` scope too if a release commits changes to `.github/workflows/`.
- A CI workflow triggered by the published release, which attaches the executables to it.

## License

MIT, see the `LICENSE` of the repository.
