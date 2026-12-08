---
name: vibespec-compact
description: Compress bloated project specifications by migrating enforceable claims into automated checks and shrinking the remaining prose to intent plus a pointer. Use when specs have grown too long or too expensive to load, when the user asks to compress, slim down, or compact the specs, or to move spec invariants and documented behavior into tests, linters, types, or CI. Do not use for detecting spec-code drift (that is vibespec-check) or updating specs after a code change (that is vibespec-update).
---

# Spec Compact

Compress a spec system by moving everything a machine can check into automated enforcement and shrinking what remains to intent plus a pointer. Where `vibespec-check` asks *whether specs are true*, this skill asks *whether they need to be prose*. It never edits `specs/` directly — every spec change is routed through `vibespec-update` — while the enforcement artifacts (tests, type definitions, lint rules, structural scripts) are created by this skill itself, in the project's code.

**This is an interactive process that proposes deletions.** Deletions are applied only in batches the user has explicitly approved — never silently, never ad hoc.

---

## When to Invoke

- User explicitly asks to compress, compact, slim down, or shrink the specs
- Specs have grown faster than the code they describe — loading them wastes agent context
- User asks to turn spec invariants or documented behavior into tests or automated checks
- After a `vibespec-check` pass came back clean but the specs are still heavy
- Periodically, as spec hygiene alongside drift checking

**Do NOT use for:**
- Detecting drift between specs and code → that is `vibespec-check`
- Updating specs after a code change → that is `vibespec-update`
- Creating a new spec document → that is `vibespec-create`

---

## Procedure

### Phase 0 — Confirm scope and baseline

1. Locate the spec system (`specs/INDEX.md`, `specs/META.md`). **If no `specs/` directory exists, abort** — there is nothing to compact and no spec system to preserve. Do not invent one, and do not fall back to plain code work.
2. Ask the user (or infer from context) what scope to compact:

| Scope | What it compacts |
|-------|------------------|
| **Single spec** | One specific spec file |
| **Domain** | All specs in a domain directory |
| **Contracts** | All contract specs |
| **Full** | Entire `specs/` tree |

3. Run the project's existing checks — whatever the project defines as its tests, lint, and typecheck — and record the result. This is the baseline the later phases compare against. If the baseline is red, you will not be able to tell your damage from pre-existing damage: report it and ask whether to continue. If the checks cannot be run at all in this environment, say so and stop — every later phase depends on actually running them, and simulated results are forbidden.
4. Warn the user what the session will involve: proposed deletions (applied only after batch approval), new enforcement artifacts in the project's check infrastructure, and temporary apply-and-revert experiments on spec files that test contested deletions before anything is finalized.

### Phase 1 — Inventory and categorize

1. Read every spec in scope **fully** — the discipline `vibespec-update` demands: understand the whole document before proposing to remove any part of it.
2. Atomize each spec into single statements: every bullet, table row, invariant, code block, Key Files entry, and prose sentence that asserts something. Split compound statements — "retries 3 times *because* the upstream bills per call" is one checkable claim plus one piece of intent.
3. Assign each statement exactly one category:

| Category | A statement that… | Example | Default action |
|----------|-------------------|---------|----------------|
| **DUPLICATES_CODE** | Restates what the code itself already says, only in prose | A function catalog that copies every signature verbatim; a type section duplicating a struct the compiler checks | Delete |
| **ENFORCABLE** | Asserts something a machine can check | "The scheduler retries failed jobs 3 times"; "domains never import the CLI layer" | Migrate to enforcement, compress to a pointer |
| **INTENT** | Carries rationale, constraints, or preferences that no machine checks | "Retries are idempotent because the upstream bills per successful call" | Keep, compress wording |
| **NAVIGATION** | Routes an agent to files and documents | Key Files entries, INDEX.md rows, cross-references, section anchors | Protected — never removed, never "compressed" |
| **HISTORICAL/ADR** | Records decisions and their history | Anything under `specs/decisions/` | Immune — only its cross-references are verified |

4. Present the inventory before touching anything: per spec, the count per category and the current line count. The user should see the shape of the change before it starts.

Tie-breakers for ambiguous statements:

- **DUPLICATES_CODE vs INTENT** → INTENT. Deletion requires proof of redundancy; doubt defaults to keeping.
- **ENFORCABLE vs INTENT** → ENFORCABLE when a check guarding it against regression is worth its cost; INTENT when the check would cost more than the prose it replaces.
- A statement can be both checkable and motivational — split it: the claim migrates to an artifact, the why stays as INTENT.

### Phase 2 — Migrate the enforceable

For each ENFORCABLE statement, in this order:

1. **Search for existing enforcement first.** The project may already have a test, lint rule, or schema that covers the claim. Pointing at existing enforcement is the cheapest migration — write a new artifact only when none exists.
2. Choose the artifact **kind**:

| Statement kind | Enforcement artifact kind |
|----------------|---------------------------|
| Behavior (input → output, retry counts, error codes, event emissions) | Test |
| Layer or import boundary ("X never imports Y") | Architectural / import test |
| Contract (interface shape, payload fields, event names) | Type or schema definition |
| Format rules (META/INDEX structure, cross-reference integrity, naming conventions) | Structural script |

The table names the **kind** of artifact, not the tool. The concrete mechanism — which test framework, which linter, whether a boundary becomes an import check or a lint rule, whether a script runs locally or in CI — is decided by the project's stack on the spot: read the repository to find where tests live, how they run, and which lint configuration exists. If the project has no infrastructure for that artifact kind, do not invent it — ask the user, or keep the statement as INTENT and record the skip.

Worked examples — statement → category → artifact kind → the compressed replacement line, for every document type, plus the protected-navigation counter-example and the ADR-immunity case — are in `references/enforcement-examples.md`. Load it when migrating statements from a document type you have not compacted before.

3. Write the artifact following the project's existing conventions — reuse its suites, fixtures, and utilities.
4. **Prove the artifact.** Run it: it must pass on the current code. Then, whenever a violating variant can be constructed, build it — temporarily break the code, or feed the input the statement forbids — watch the check fail, and restore. A check that has never failed is not enforcement; it is decoration. When no violating variant can be constructed, passing on the current code is the only proof available — record the artifact as pass-only in the summary.
5. Wire the artifact into the entry point where the project already runs its checks (test registration, lint configuration, CI pipeline). If the project has no such entry point, note it in the report instead of building CI uninvited.

**A new check that fails on the current code is a drift finding, not a compaction bug.** The statement is not true of the code. Stop migrating it and report it — the `vibespec-check` resolution applies (the user decides whether to trust the code or the spec). Never silently edit either side to make the check pass.

### Phase 3 — Compress the prose

Compose the compressed replacement for each spec — composed, not yet applied:

- **ENFORCABLE** → one pointer line: a compressed sentence of intent plus the enforcement pointer.

  Before (prose):
  > The router validates every incoming route against the registered table. Unknown routes are rejected with a 404 and logged at warning level so on-call can spot probes.

  After (pointer):
  > Unknown routes fail closed with a 404 — enforced by `unknown-route-returns-404` (router suite).

  Pointer rules: name the artifact by its **stable identifier** — test name, suite, rule id, schema file — never a line number (lines drift on the first edit; names stay searchable). Verify the named artifact exists before writing the pointer.

- **INTENT** → keep, compress: strip restatement of what the code or the pointer already says; keep the why and the constraint. Declarative voice, affirmative invariants ("X always does Y") — the `vibespec-update` prose rules apply.
- **DUPLICATES_CODE** → mark for deletion and group deletions into **one batch per spec**. Mark each deletion *obvious* or *contested* — Phase 4 ablates the contested ones.
- **NAVIGATION** and **HISTORICAL/ADR** → leave byte-for-byte. If a navigation entry is stale (a path that no longer exists), report it as a finding for `vibespec-check`; do not repair it in passing.

Sections survive: compaction removes statements, never sections. The document structure defined in META.md stays intact, and a section whose every statement migrated becomes a list of pointer lines — the section itself is never deleted. `vibespec-update` enforces this when applying.

### Phase 4 — Ablate contested deletions

A deletion is **contested** when information loss is plausible: the statement overlaps INTENT, or other parts of the spec (or other specs) appear to lean on it. Obvious duplicates skip this phase.

For each contested deletion batch:

1. **Apply the deletion for real** — route the edit through `vibespec-update`, exactly as the final change would look.
2. Immediately verify:
   - The project's checks are still green — including every Phase 2 artifact.
   - Navigation is intact: cross-references into the spec resolve; INDEX.md and Key Files are untouched.
   - Nothing was orphaned: search the spec tree for references to the deleted statement.
   - Cold re-read: the compacted section still answers the questions it exists to answer, and a reader following its pointers lands on enforcement that exists.
3. Any failure → **restore immediately** (again through `vibespec-update`) and recategorize the statement as INTENT. For a large failed batch, restore the whole batch first, then bisect: re-ablate deletions one by one to find the one carrying the loss.
4. Record the evidence: what was tested, what failed, what was restored.

**Still contested after a clean ablation?** When the batch comes back green but information loss remains plausible — and the batch is large enough that being wrong would hurt — escalate before proposing the deletion: read `references/ablation-protocol.md` and run the full empirical evaluation (A/B/C conditions, N isolated runs per condition, blind judging, a decision rule fixed before the first run).

**Ablation is applied, not imagined.** The file must actually change and the checks must actually run against the changed tree. Predicting the outcome in your head is a simulated ablation, and it is worth nothing. The experiment leaves evidence, not damage — the batch is restored the moment verification finishes, and nothing stays deleted without the Phase 5 approval.

### Phase 5 — Approve batches, apply, report

1. Present each finalized deletion batch: what is deleted, its category, the pointer that replaces it (if any), and the ablation evidence.
2. Apply the **approved** batches — the compressed candidates with their approved deletions — through `vibespec-update`. Rejected deletions return to the candidate as INTENT. An approved, ablated batch re-applies already-verified text: the final write is a replay of a proven change.
3. Emit the summary:

```
SPEC COMPACT SUMMARY
══════════════════════════════════════════
Scope: [what was compacted]
Specs processed: N
Size: N lines → N lines (−N%)

Statements categorized:
  DUPLICATES_CODE:  N — N deleted (N/N batches approved)
  ENFORCABLE:       N — N migrated (N tests, N types/schemas, N scripts),
                       N already enforced, N kept as INTENT
  INTENT:           N — N compressed
  NAVIGATION:       N — protected, untouched
  HISTORICAL/ADR:   N — immune, untouched

Enforcement artifacts: N created — N proven by failing on a violating
  variant, N pass-only; N wired into the project's checks, N unwired
Ablation: N contested deletions tested — N passed, N restored
Drift findings: N — routed to vibespec-check
```

---

## Gotchas

| Trap | Why it's bad | What to do |
|------|--------------|------------|
| Deleting navigation along with prose | Key Files, INDEX rows, and cross-references are the map — the reason prose is deletable at all | Never delete the map: compact the territory description, never the routes through it |
| Pointers that name line numbers | Lines drift on the first edit; a rotted pointer is worse than the prose it replaced | Point at test names, suites, rule ids, schema files — stable and searchable |
| Unproven checks | A check that has never failed guards nothing | Every artifact must pass on current code and fail on a constructed violating variant whenever one can be built |
| Simulated ablation | Predicted outcomes hide real information loss until an agent needs the missing fact | Apply, run the checks, restore — for real, every time |
| "Fixing" a red new check by editing the code or spec | Masks drift as compaction work | Route it to `vibespec-check` resolution; never touch either side silently |
| Deleting without approval | Silently lost intent is exactly the failure this skill exists to prevent | Batches per spec, explicit approval, ablation evidence attached |
| Rewriting a spec instead of compacting it | Scope creep; rewrites lose carefully worded invariants | When deletion candidates outnumber survivors, propose a rewrite through `vibespec-update` and stop compacting that file |

## Efficiency Notes

- Process the largest specs first: bloat concentrates there, and categories are easiest to see at scale.
- For Full scope, run the phases per spec — complete one file before starting the next; a half-processed tree is harder to reason about than a fully-processed file.
- Prefer pointing at existing enforcement over writing new artifacts; search before you build.
- Run this skill when `vibespec-check` is green — compacting stale specs cements drift into pointers to wrong behavior.

## References

| File | Contents |
| ---- | -------- |
| `references/enforcement-examples.md` | Worked before/after migration examples per document type — statement → category → artifact kind → the compressed replacement line; includes the protected-navigation counter-example, the ADR immunity case, and the spec system's own format rules as structural-script candidates |
| `references/ablation-protocol.md` | Full A/B/C empirical evaluation of a still-contested deletion — pre-registration, isolated runs, transcript verification, blind judging, decision rule fixed in advance |
