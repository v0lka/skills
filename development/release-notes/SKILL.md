---
name: release-notes
description: Update a project's CHANGELOG.md with a new release section and derive publishable GitHub release notes from it, mining commits, pull requests, actual diffs, and first-party dependency repositories as evidence. Use when the user asks to update the changelog, prepare release notes for a release, or draft the description of a GitHub release. Do not use for reviewing commits or code changes, writing code, or one-off prompts never intended for publication.
license: MIT
compatibility: Requires a git checkout of the target repository (plus checkouts of first-party dependency repositories when their changes fall inside the release window). The GitHub CLI (gh) is used for pull-request metadata when available.
---

# Release Notes

This skill produces two artifacts from one evidence pass over a release window: a new version section in the project's `CHANGELOG.md` (complete and style-matched) and release notes for the corresponding GitHub release (user-facing only, printed in chat). Every statement in both artifacts must trace to a source actually read during the run — commit bodies, pull-request descriptions, diffs, dependency changelogs — never to memory or assumption.

## When NOT to Use This Skill

- Reviewing or summarizing commits for local purposes (no release artifact requested) — that is a code-review task.
- Version bumping, tagging, or publishing a release — this skill edits documentation only; it never tags, commits, or publishes.
- A one-off "what changed?" answer for the current conversation that will never be published.

## Language

Decide the language of each artifact before writing, in this order:

1. An explicit language instruction in the user's request wins for that artifact (e.g. "notes in English" overrides everything else for the notes).
2. Otherwise, when `CHANGELOG.md` exists: the new changelog section AND the release notes follow the changelog's existing language.
3. Otherwise (no `CHANGELOG.md`): both follow the user's request language, and the changelog is bootstrapped with a `# Changelog` title above the new section.

## Phase 1 — Establish the Release Window

1. **Target version** — take it from the user's request; if absent, ask. Resolve what the version points at (usually the current HEAD).
2. **Baseline** — find where the previous release starts: the newest section already in `CHANGELOG.md`, the latest release tag, or the dependency pin the user names. Verify the range with the version-control history (tag list + log) so the window is non-empty and covers exactly one release.
3. **Entry point** — the request may ask for the full pipeline (changelog then notes), the changelog only, or release notes only for a version section that already exists in the changelog (that variant skips to Phase 5 and treats the existing section as the sole source). When the request is open-ended ("prepare the release"), run the full pipeline.
4. If the window is ambiguous (several candidate baselines, no version given, detached or unusual HEAD), confirm it with the user before writing anything.

## Phase 2 — Mine the Target Repository

Commits are the raw material, pull requests add intent, diffs are the ground truth.

1. List every commit in the window **with full messages** (bodies matter; merge commits included — each merge usually corresponds to a merged pull request).
2. Read pull-request descriptions for the window through the platform CLI (`gh pr view` on GitHub). Descriptions explain intent that commit subjects omit.
3. **Never trust a number blindly.** Issues and pull requests share one numbering sequence: a number seen in a commit message may be an issue, not a PR. Verify each referenced number is a PR that was actually merged inside the window; drop those that resolve to issues (a "fixes #N" relationship may still be worth mentioning if the project's changelog keeps issue links).
4. For every key commit (features, behavior changes, anything summarized in detail), inspect the **actual changes** — diffstat first, relevant hunks when the summary needs them. The entry must reflect what changed, not what the subject line claims.
5. Group the findings into candidate entries under the changelog's own section scheme (often Added / Changed / Fixed / Internal — mirror whatever the file already uses; do not invent a new scheme).

## Phase 3 — Cover First-Party Dependency Repositories

When the window includes dependency bumps of repositories from the same owner or organization, mine them too:

1. Detect the bumps: diff the dependency manifests that changed in the window (`go.mod` pins for Go modules; `package.json`, `Cargo.toml`, or the equivalent elsewhere).
2. For each first-party dependency, determine its old → new version from the pins (or the tags the user names).
3. Mine that repository across its own range: commits with bodies, pull requests, and its own changelog or release notes if it keeps one.
4. Fold the results in where the target changelog's history puts dependency updates — often an internal/toolchain entry summarizing portable changes. Dependency changes that are user-visible belong under the user-facing sections instead.
5. Transitive first-party dependencies (a dependency of a dependency) are covered the same way, one level each: summarize them, do not recurse indefinitely.

## Phase 4 — Write the Changelog Section

1. Insert the new section directly above the previous version's section, using the file's heading format exactly (e.g. `## v1.2.0 — <release date>` when headings carry dates).
2. Match the file's conventions exactly: section names, entry phrasing (a bold lead followed by the description is common), and the language decided above.
3. **Completeness is the goal here.** Include internal work — tests, toolchain, specs, docs — under the internal section. The changelog is the archive; the release notes will filter.
4. Verify every item before finishing:
   - every referenced PR was merged inside the window;
   - every referenced commit hash resolves inside the window;
   - every referenced local file or spec path exists in the repository;
   - every factual claim traces to a source read during this run.
5. Leave the file uncommitted unless the user explicitly asks for a commit.

## Phase 5 — Derive the Release Notes

Source: the changelog section for this version only, plus any extra instructions from the user. **Deliver the notes in chat** — do not write them to a file unless asked.

Use this skeleton (GitHub release convention):

```
## What's Changed

<one-sentence description — see Phase 6>

### <Section>

- <bullet>
```

1. Sections mirror the changelog's user-facing sections, same order. Drop sections with nothing user-facing (an Internal section usually drops entirely — but sweep it first, rule 3).
2. **User-facing filter** — keep what affects the user's experience: features, behavior changes, fixes, UI, performance users feel, compatibility, configuration-visible switches. Drop tests, refactorings, docs-only work, CI, and internal tooling.
3. **Sweep the dropped sections once for strays**: an internal-sourced change that happens to be user-visible (for example, a dependency engine fix that unblocks a provider) moves into the appropriate user-facing section instead of vanishing with its section.
4. Write for a user: every bullet states what changed and how the user will notice it. Rewrite internal-speak; do not copy changelog phrasing verbatim when it addresses developers.
5. **Inline every reference.** No ADR, PR, issue, spec, or ticket links — turn whatever the reader needs into plain text inside the bullet. Keep an issue link only when the project's release notes historically keep them.
6. One bullet may merge related changelog entries; a bullet must never bundle unrelated changes.

## Phase 6 — The One-Sentence Description

Placed directly under `## What's Changed`, before the first section:

- One short sentence naming the one or two areas the release is mostly about, with everything else in a trailing clause ("…rounded out with X and Y").
- Write it last, after the bullets exist. It must honestly reflect the dominant clusters of the release, not enumerate everything.
- Match the language decided above.

## Key Principles

- **Evidence over memory** — every claim traces to something read in this run; when a source is gone, re-read it or drop the claim.
- **Numbers lie until verified** — PR vs issue, hash ranges, merged vs open.
- **Two filters, one evidence** — the changelog is complete (including internal work); the notes keep only what a user experiences. Never skip a section wholesale without sweeping it for user-visible strays.
- **The description is a summary of focus areas, not a table of contents.**
- **Chat is the delivery channel** for release notes; the changelog is the only file this skill edits.
