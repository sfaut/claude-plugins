# sfaut-plugins

Claude Code plugins of Sébastien Faut, published as a marketplace.

| Plugin | What it does |
|---|---|
| [github-tickets](plugins/github-tickets/README.md) | Handles the GitHub tickets of a repository with the native issue statuses. |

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
