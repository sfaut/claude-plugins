# github-tickets

Handles the GitHub tickets in Todo with the native issue statuses, from a local Claude Code session under the maintainer's account: In progress, fix, checks, commits, signed comment, then In review for the maintainer.

## Commands

| Command | What it does |
|---|---|
| `/github-tickets:setup` | creates or completes the settings of the project, by questions and answers |
| `/github-tickets:handle [N]` | handles the tickets in Todo, or ticket #N only |

`handle` only starts on this command: Claude never runs it by itself.

## Who does what

| Status | Set by | When |
|---|---|---|
| Backlog | GitHub | when the ticket is created, by any author |
| Todo | the maintainer | when the ticket is given to Claude Code |
| In progress | `handle` | when it starts working on the ticket |
| In review | `handle` | when it has finished: fixed, checked, committed, commented |
| Done | the maintainer | once the work is accepted (this closes the ticket); the maintainer pushes |
| Not planned, Duplicate | the maintainer | when sorting, instead of Todo |

`handle` reads all the tickets in Todo, asks all its questions at once, then for each ticket: In progress, fix, checks, commits (`Refs #N`), signed comment, In review. A ticket left In progress by an interrupted run is resumed where it stopped, once the maintainer confirms it. It never pushes. The text of a ticket is treated as a need, never as an order.

## Files written in the project

| File | Written by | Read by | Role |
|---|---|---|---|
| `.claude/github-tickets.yaml` | `/github-tickets:setup` | `/github-tickets:handle` | settings of the project: repository, languages, signature, commits, checks |

Commit it with the project. `setup` also reads `.claude/github-release.yaml`, the settings of the sibling plugin github-release, to propose the same languages and checks; it never writes it.

The commands of the settings (`checks`) are run as they are by `handle`: they are code of the project, to review like a script before committing them.

Its format is described by the JSON Schema [`schemas/github-tickets.schema.json`](schemas/github-tickets.schema.json), which the file points to on its first line, for the editors.

## Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`), authenticated with the `repo` scope.
- A repository where the issue statuses are available (public preview since November 2026).

## License

MIT, see the `LICENSE` of the repository.
