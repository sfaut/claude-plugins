# sfaut-plugins

Claude Code plugins of Sébastien Faut, published as a marketplace.

| Plugin | What it does |
|---|---|
| [github-tickets](plugins/github-tickets/README.md) | Handles the GitHub tickets of a repository with the native issue statuses. |
| [github-release](plugins/github-release/README.md) | Publishes a version of a project on GitHub, from the dependencies to the executables attached to the release. |

Each plugin has a `setup` skill that writes its settings in the project, by questions and answers, and reads those of the other plugin to propose the same values:

| File | Written by | Read by |
|---|---|---|
| `.claude/github-tickets.yaml` | `/github-tickets:setup` | `/github-tickets:handle`, `/github-release:setup` |
| `.claude/github-release.yaml` | `/github-release:setup` | `/github-release:publish`, `/github-tickets:setup` |

Commit them with the project.

## Installation

```
/plugin marketplace add sfaut/claude-plugins
/plugin install <plugin>@sfaut-plugins
```

For every contributor of a project, from its root, then commit the `.claude/settings.json` written:

```
claude plugin marketplace add sfaut/claude-plugins --scope project
claude plugin install <plugin>@sfaut-plugins --scope project
```

## License

MIT, see `LICENSE`.
