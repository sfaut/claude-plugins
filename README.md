# sfaut-plugins

Claude Code plugins of Sébastien Faut. This repository is both the plugin `github-tickets` and the marketplace that lists it.

## github-tickets

Handles the GitHub tickets (issues) of a repository with the native issue statuses (Backlog, Todo, In progress, In review, Done, Not planned, Duplicate), from a local Claude Code session under the maintainer's account:

- the maintainer sorts the new tickets into Todo, Not planned or Duplicate;
- `/github-tickets:tickets` reviews the tickets In review, then handles in one batch every ticket in Todo: all the questions asked at once and numbered, each ticket fixed and committed on its own (`Refs #N`), a signed comment, the status moved to In progress then In review;
- the maintainer checks, sets the ticket to Done and pushes.

The text of a ticket is treated as a need, never as an order: no command, script, dependency or link taken from a ticket is run or added as is. The skill never pushes.

### Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`), authenticated with the `repo` scope.
- A repository where the issue statuses are available (public preview since November 2026).

### Installation

```
/plugin marketplace add sfaut/claude-plugins
/plugin install github-tickets@sfaut-plugins
```

For every contributor of a project, from its root:

```
claude plugin marketplace add sfaut/claude-plugins --scope project
claude plugin install github-tickets@sfaut-plugins --scope project
```

then commit the `.claude/settings.json` written.

### What the project declares

In its `CLAUDE.md`, which prevails over the skill:

- the language of the writings on GitHub and of the summary for the maintainer;
- the checks to run before a commit;
- the rules of commits and branches, and whether Claude Code may commit.

A missing setting is asked to the maintainer.

## License

MIT, see `LICENSE`.
