---
name: publish
description: Publishes a version of the current project on GitHub - checks the tag and the branch, updates the dependencies, runs the checks, writes the changelog, submits it to the maintainer, then after approval commits the preparation, pushes the branch and the tag, creates the release and follows its CI until the executables are attached. Use it when the maintainer gives a version tag to publish.
argument-hint: "vX.Y.Z [--dry-run]"
disable-model-invocation: true
---

# Publish a version

Publishes the version given as argument (`vX.Y.Z`), or only shows what it would do with `--dry-run`, from the local main branch: what is already on GitHub, the local commits, and the update of the dependencies made here. Nothing is pushed before everything is checked with the updated dependencies and the maintainer has approved.

## Files

| File | Written by | Role |
|---|---|---|
| `.claude/github-release.yaml` | `/github-release:setup` | settings read by `publish`; never written by it |
| changelog (`changelog.file`) | `publish` | the approved entry added at the top |
| manifests and lock files | `publish` | dependencies updated, version raised (`version_bump`) |
| documentation sections (`docs`) | `publish` | held-back dependencies, known advisories and workarounds kept up to date |
| release notes | `publish` | temporary file outside the project, the changelog entry without its heading |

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

## GitHub

Everything goes through `gh`, under the maintainer's account, with `--repo <repo>`, `<repo>` being the `repository` of the settings. On Windows, `gh` is sometimes missing from the session's `PATH`: call it by its full path, `C:\Program Files\GitHub CLI\gh.exe`.

`gh issue list` gives neither the status nor the type of a ticket; they go through the REST API:

- read: `gh api "repos/<repo>/issues?state=all&per_page=100" --paginate --jq '.[] | select(.pull_request == null) | "\(.number)\t\(.status.name)\t\(.type.name)\t\(.title)"'`.

If the tickets returned carry no `status` key at all, the issue statuses are not available on the repository: the changelog cites only the tickets found through the `Refs #N` of the commits, sorted by their type (or their labels when they have none), and the submission of step 5 says so, suggesting to enable the statuses (public preview since November 2026). A ticket whose `status` is `null` was never sorted: it counts as Backlog.

`publish` is the only exception to a "read-only Git" rule of the project or the user, and only for: the commit of the dependencies, the preparation commit, the push of the main branch and of the tag, the creation of the release, and the deletion of the merged branches approved at step 5. Never a forced push, never a rewrite of history.

## Dry run

With `--dry-run`, `publish` changes nothing, neither in the project nor on GitHub, and stops after step 5:

- step 2 as is (it only reads);
- step 3 reduced to reading: versions available (`outdated`), advisories (`audit`) compared with `docs.advisories`, workarounds and held-back dependencies listed; no constraint raised, no lock file updated, no service started, no check run, no commit;
- step 4: the changelog drafted from the history and the tickets, shown in the conversation, not written;
- step 5: the submission shown as a report, the dependency updates being those that would be tried.

At the end, `git status` shows the working tree as it was before. The resumption below does not apply to a dry run.

## Resumption

An interrupted run leaves traces; before step 2, look for them, from the most advanced:

| Trace found | Step reached | Resume at |
|---|---|---|
| release vX.Y.Z on GitHub (`gh release view vX.Y.Z`) | 8 done | step 9 (CI), then 10 |
| tag vX.Y.Z on `origin` (`git ls-remote --tags origin vX.Y.Z`), no release | tag pushed | end of step 8: create the release |
| `origin/<branch>` holds "Prepare version X.Y.Z", no tag | 7 done | step 8 |
| local "Prepare version X.Y.Z", not pushed | 6 done | step 7 |
| local "Update the dependencies" after the last tag, no preparation | 3 done | step 4 |

The tag check of step 2 (higher than the last one) does not apply to the tag of the version being resumed. Tell the maintainer the step reached and where the run resumes, and wait for the answer before going on. A trace that does not fit this table (tag on another commit, release without tag) is reported, never repaired alone.

## Steps

1. **Settings**: read `.claude/github-release.yaml` and check it against the JSON Schema of the plugin, `schemas/github-release.schema.json` (two folders above this skill). Missing, a key missing, or a `version` below 1: stop and ask the maintainer to run `/github-release:setup`. Another error (type, unknown key): stop and show it. A `version` above 1 comes from a newer plugin: stop and ask the maintainer to update it (`claude plugin update github-release@sfaut-plugins`). Below, `<branch>` is `branch`.
2. **Checks before starting**: the tag has the `vX.Y.Z` format (pre-releases such as `-rc.1` are not handled) and is higher than the last one (`git tag --list --sort=-version:refname`; no tag yet: this is the first version); the working tree is clean. After `git fetch`, `<branch>` is identical to `origin/<branch>` or ahead of it, never behind nor diverged: otherwise stop and report it. Note the commit of `origin/<branch>` and the local commits not pushed: they go into the release.
3. **Dependencies**, for each entry of `dependencies`, from its `cwd`:
   - note the versions available (`outdated`), raise the constraints of the `manifests` to the latest versions, major versions included, then update the lock files (`update`). A `pinned` dependency stays pinned while its `reason` holds.
   - start the `services`, then run each command of `checks` from its `cwd` (the root of the project by default), its output redirected to a log; only exit code 0 passes, judged on the exit code and the whole summary of the log, never on a filtered excerpt.
   - a failing check is fixed by adapting the code to the new version; if the fix is not simple, the dependency goes back to its previous version, is documented in `docs.held_back` (version kept, version tried, cause, date) and reported at step 5. A held-back dependency is only tried again if a version newer than the one tried is out, or its cause is gone; its entry follows (new try noted, or entry removed once up to date).
   - run the `audit` commands and compare their advisories with `docs.advisories`: a new advisory, a patched version now out, or a change of exposure is reported at step 5; a known advisory that is gone has its entry removed.
   - check each workaround of `docs.workarounds` against the updated version of its dependency (for a bug, the reproduction of its draft in `docs.upstream_drafts`): a workaround no longer needed is removed from the code with its entry and its draft, under all the checks; one still needed is kept.
   - commit on its own: "Update the dependencies". Do not push.
4. **Changelog**, from `git log --oneline <previous tag>..<branch>`, for the users of the project, in the `languages.changelog` language. For the first version, there is no previous tag: the whole history is read, and the changelog presents what the project does and its main features, without listing the changes one by one nor the dependencies.
   - several commits can fit in one line; commits without visible effect are summarised or left out.
   - every change coming from a ticket cites it with its link, `[#12](https://github.com/<repo>/issues/12)` (a bare `#12` is not a link in a file). Tickets are found through the `Refs #N` of the commits, then compared with the list of the tickets, their status and their type (see "GitHub"). The changelog tries to cite every ticket handled since the previous tag (status Done, or In review); a ticket whose change is not in the history is reported at step 5.
   - the type of a ticket gives its section: Bug → 🐞 Bug fixes, Feature → ✨ New features, Task → ⚙️ Internal improvements or 📝 Documentation.
   - every change of a direct dependency since the previous tag (added, removed, replaced, other version) goes under ⚙️ Internal improvements, with its old and new versions; a replacement gives its reason.
   - one section per icon, in this order, empty sections left out except the first: 🚀 Launch, ✨ New features, 💥 Breaking changes, 🗑️ Removed features, 🐞 Bug fixes, 🔒 Security, ⚙️ Internal improvements, 📝 Documentation.
   - 🚀 Launch, always present, is a short paragraph of prose that introduces the version by its most important kind of change, in this order: new features, breaking changes, security fixes, bug fixes, then internal improvements and documentation. A version with one new feature and three bug fixes is introduced by its feature, the fixes coming after it. With a new feature, the paragraph opens with "We are proud to announce <project> vX.Y.Z"; otherwise its first words say what the version is (a security release, a maintenance release…). Breaking changes are always named there, with an invitation to read them before upgrading.
5. **Submission** to the maintainer, in the `languages.summary` language, who approves or asks for changes: the changelog; the commit of `origin/<branch>` noted at step 2; the local commits that leave with the version; the dependencies held back (with their reason); the news of the advisories; the workarounds removed or kept; the branches merged into `<branch>`, local and remote (`git branch --all --merged origin/<branch>`), to delete at step 10. Nothing is pushed without approval.
6. **Preparation commit** "Prepare version X.Y.Z": the approved entry at the top of `changelog.file` (created with a `# Changelog` heading if it does not exist), above the previous ones, under a `## vX.Y.Z (YYYY-MM-DD)` heading, its sections as `###` headings; the version raised to X.Y.Z by each entry of `version_bump` if it is not already; `[skip ci]` in the body of the message if `ci.skip_push` (GitHub then starts no CI for the push, the release runs it on the same commit).
7. **Push**: after `git fetch`, `origin/<branch>` must still be the commit submitted at step 5 (another commit would be missing from the changelog): otherwise stop. Push `<branch>` in one go (`git push origin <branch>`), without forcing.
8. **Tag and release**: `git tag --annotate vX.Y.Z --message "<project> vX.Y.Z" origin/<branch>`, `git push origin vX.Y.Z`, then `gh release create vX.Y.Z --repo <repo> --verify-tag --title vX.Y.Z --notes-file <notes>`, the notes being the changelog entry without its heading.
9. **CI**: follow the run of the release (`gh run watch`) until every file of `ci.artifacts` is attached (`gh release view vX.Y.Z --json assets`). On failure, the release stays without its files: report it with the cause. The release and the tag are only deleted with the maintainer's agreement.
10. **Branches**: once the release is published, delete the branches approved at step 5, local (`git branch --delete <branch>`) and remote (`git push origin --delete <branch>`). A branch not merged is kept.
