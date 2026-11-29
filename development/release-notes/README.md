# Release Notes

A standalone [Agent Skill](https://agentskills.io/specification) that updates a project's `CHANGELOG.md` for a new release and derives publishable GitHub release notes from the new section. Evidence comes from commits, pull-request descriptions, actual diffs, and first-party dependency repositories — every claim is verified against sources read during the run.

## When to use

| Situation                                                              | Use this skill |
| ---------------------------------------------------------------------- | -------------- |
| Updating `CHANGELOG.md` with a new release section                     | ✅             |
| Preparing GitHub release notes from a changelog section                | ✅             |
| Both in one pass (changelog, then notes)                               | ✅             |
| Release notes requested in a language different from the changelog     | ✅ (explicit instruction wins) |
| Reviewing or summarizing commits for local purposes                    | ❌             |
| Tagging, version bumping, or publishing a release                      | ❌             |

## How it works

```
Establish window  ──►  Mine repository(ies)  ──►  Write changelog  ──►  Derive release notes
```

1. **Establish the release window** — target version and baseline (previous tag or the newest changelog section), plus the entry point: full pipeline, changelog only, or notes only for an existing section.
2. **Mine the repository(ies)** — commit bodies, pull-request descriptions (via the platform CLI), actual diffs of key commits, and — when the window contains first-party dependency bumps — the dependency repos' own ranges. PR/issue numbers are verified, never trusted.
3. **Write the changelog section** — complete and style-matched (internal work included), with a verification pass over PR merges, commit hashes, and referenced file paths.
4. **Derive the release notes** — user-facing filter over the same evidence: `## What's Changed` + a one-sentence description of the release's dominant areas + per-section bullets, every reference inlined as plain text, printed in chat.

### Language

An explicit language instruction in the request wins. Otherwise both artifacts follow the changelog's language, or the user's request language when no changelog exists yet.

## Bundled resources

| File      | Purpose                                                                                                    |
| --------- | ---------------------------------------------------------------------------------------------------------- |
| `SKILL.md` | Skill definition: the mining → changelog → release-notes procedure, the output skeleton, and verification rules |

## Compatibility

The skill is agent-agnostic. It requires a git checkout of the target repository (and of first-party dependency repositories when their changes fall inside the window); the GitHub CLI is used for pull-request metadata when available.

The skill follows the [Agent Skills specification v1](https://agentskills.io/specification).

## License

MIT
