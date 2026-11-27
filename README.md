# sfaut-plugins

Claude Code plugins of Sébastien Faut, published as a marketplace.

| Plugin | What it does |
|---|---|
| [github-tickets](plugins/github-tickets/README.md) | Handles the GitHub tickets in Todo with the native issue statuses: In progress, fix, checks, commits, signed comment, then In review for the maintainer. |
| [github-release](plugins/github-release/README.md) | Publishes a version on GitHub: dependencies updated and checked, changelog approved by the maintainer, tag, release, and its CI followed until the executables are attached. |

Each plugin has a `setup` skill that writes its settings in the project, by questions and answers, and reads those of the other plugin to propose the same values:

| File | Written by | Read by |
|---|---|---|
| `.claude/github-tickets.yaml` | `/github-tickets:setup` | `/github-tickets:handle`, `/github-release:setup` |
| `.claude/github-release.yaml` | `/github-release:setup` | `/github-release:publish`, `/github-tickets:setup` |

Commit them with the project.

## Installation

Adding the marketplace installs nothing: it lists the plugins, each installed on its own. For example, `github-tickets` alone:

```
/plugin marketplace add sfaut/claude-plugins
/plugin install github-tickets@sfaut-plugins
```

`/plugin` without argument also opens the marketplace, to pick the plugins to install. Each plugin works alone: without the other, its `setup` proposes the defaults it detects in the project.

| Scope | Command | Effect |
|---|---|---|
| user (default) | `/plugin install github-tickets@sfaut-plugins` | for yourself, in all your projects |
| project | `claude plugin install github-tickets@sfaut-plugins --scope project` | written in `.claude/settings.json`, committed for every contributor |
| local | `claude plugin install github-tickets@sfaut-plugins --scope local` | for yourself, in this project only, nothing committed |

For the project scope, run from the root of the project, then commit the `.claude/settings.json` written:

```
claude plugin marketplace add sfaut/claude-plugins --scope project
claude plugin install github-tickets@sfaut-plugins --scope project
```

## Versions

Each plugin has its own version, in the `version` of its `.claude-plugin/plugin.json`. Claude Code only gives a new version to its users when that number changes: any change to a plugin raises it, and is described in [`CHANGELOG.md`](CHANGELOG.md). Each version is tagged `<plugin>--vX.Y.Z` (`claude plugin tag plugins/<plugin> --push`). The CI validates the marketplace and each plugin on every push.

## License

MIT, see `LICENSE`.
