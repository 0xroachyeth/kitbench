---
name: changelog
description: Write the next CHANGELOG entry from git history. Reads commits and merged PR titles since the last tag, groups them into Added / Changed / Fixed / Removed / Security in Keep a Changelog style, rewrites them in user-facing language, suggests the semver bump, and inserts the entry at the top of CHANGELOG.md. Use when the user says "/changelog", "write release notes", "update the changelog", or before a release.
---

# /changelog: commits → user-facing release notes

## Steps
1. **Range.** `git describe --tags --abbrev=0` gives the last tag (none → whole history, ask whether to start at 0.1.0). Collect `git log <tag>..HEAD --no-merges --pretty='%h%x09%s%x09%b'`. If `gh` is available and the remote is GitHub, also list PRs merged since the tag date (`gh pr list --state merged --search "merged:>=<date>" --json number,title,body,labels`) and prefer PR titles over commit subjects.
2. **Drop noise:** formatting, typo-only, CI-only, version-bump and merge commits, reverted pairs (commit + its revert both disappear).
3. **Classify** each remaining change: Added, Changed, Deprecated, Removed, Fixed, Security. Conventional-commit prefixes help (`feat` → Added, `fix` → Fixed, `perf`/`refactor` with visible effect → Changed) but read the diff (`git show --stat <sha>`) when the subject is vague.
4. **Rewrite for users,** not developers: what changed for them, in present tense, one line each, no hashes in the text. `fix: null check in parser` becomes "Fixed a crash when the config file is empty." Reference PRs as `(#123)` when they exist.
5. **Breaking changes** go first under a bold **Breaking** line inside Changed/Removed, with a one-line migration note.
6. **Version:** suggest the semver bump (breaking → major, unless still 0.x → minor; Added → minor; else patch). Show the reasoning in one line and use the user's choice if they gave one.
7. **Write:** create CHANGELOG.md with the Keep a Changelog header if missing; insert `## [x.y.z] - YYYY-MM-DD` above the previous entry; keep an `## [Unreleased]` section empty at top if the file already uses one. Update the compare links at the bottom if the file has them.
8. **Show** the entry and the diff of CHANGELOG.md. Don't commit or tag unless asked.

## Quality bar
- Every line answers "what is different for me?"
- No entry for internal-only changes unless the project's audience is developers using its internals.
- Max ~15 lines per release; merge related items.
