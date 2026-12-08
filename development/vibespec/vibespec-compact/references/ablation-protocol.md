# Ablation Protocol

**Load condition:** read this file only when a Phase 4 deletion batch is still
contested after the quick apply-and-revert ablation — the checks came back green,
but information loss remains plausible, and the batch is large enough that being
wrong would hurt. For everything else the main procedure is enough; this file is
the escalation path for that one situation.

It answers one question: **does an agent doing real work still succeed with the
compacted specs?** The quick ablation proves the project still *verifies* after a
deletion; it cannot prove an agent can still *find what it needs*. This protocol
measures that directly — the same task under three spec conditions, blind
judging, and a decision rule fixed before any run.

## Non-negotiable rules

1. **Pre-register before the first run.** N, margin, rubric, condition
   definitions, and the decision rule are written down before anything executes.
   Values may be overridden only before the first run; afterwards the
   pre-registration is frozen.
2. **Nothing is invented.** Never present an unexecuted run as executed — not a
   score, not a transcript, not a median. A run that could not be performed does
   not exist in the table; the gap is reported, not papered over.
3. **All runs are reported.** Medians are computed over every run of a
   condition. Dropping an unfavorable run, re-rolling until one looks good, or
   reporting best-of is fabrication.
4. **Blindness breaks only after scores are locked.** The judge never sees the
   condition mapping; it is unblinded after all scores are recorded.
5. **Degrade honestly.** When the environment cannot isolate, say so and defer —
   see *Degraded mode*. Approximating the experiment silently is the exact
   failure this protocol exists to prevent.

## Pre-registration block

Fill this in — in the conversation or a scratch note — before the first run:

```
PRE-REGISTRATION
Task: <verbatim task prompt — frozen, identical for every run>
N: 3 runs per condition (9 total)                     [default]
Order: interleaved — A,B,C · A,B,C · A,B,C            [default]
Conditions:
  A = current specs, untouched                        (control)
  B = compacted specs — the candidate batch applied    (under test)
  C = no specs available to the agent                 (baseline)
Rubric: 1–5 overall quality of diff and artifacts
  5 — correct, complete, follows documented intent
  3 — core correct, minor gaps or deviations
  1 — misses the task's core requirement
Margin: 1.0 rubric point                              [default]
Decision rule: accept the deletion iff
  median(B) >= median(A) − margin AND median(B) >= median(C) + margin
  otherwise restore; ties and missing runs restore
Judge: cross-model if the environment routes one; else self-blind
  (weaker — must be labeled as such in the report)
```

## The three conditions

| Condition | Worktree contains | What it measures |
|-----------|-------------------|------------------|
| **A — current** | The spec tree exactly as it is today | Control: performance with the current specs |
| **B — compacted** | The candidate applied — deletions gone, pointers in place | The change under test |
| **C — baseline** | No specs available to the agent | How much the spec system contributes at all |

Read the pairings, not just the point estimates:

- **A − B** is the price of compaction. Within margin → the deletion is cheap.
- **B − C** is the value the compacted specs still deliver. Near zero →
  compaction reduced the spec system to decoration → restore.

## The representative task

One task, chosen before anything runs, identical verbatim in every run:

- It must **exercise the area the contested deletions come from** — a task
  answerable from the code alone measures nothing about the specs.
- It must be **completable in a single session** and leave **objective
  artifacts**: a diff, tests that run, files produced.
- Its prompt is **frozen verbatim** into the pre-registration. Rewording it
  between runs invalidates the comparison.

## Isolation setup

1. Pick the base commit: the current tree, Phase 2 artifacts in place, checks
   green.
2. Create **one git worktree per condition**, all from that same base commit.
3. In worktree **B**, apply the compacted spec text — route the edit through
   `vibespec-update`, then commit. In worktree **C**, make the specs genuinely
   unreachable (move the `specs/` tree out of the worktree, or empty it) and
   commit. Worktree **A** stays untouched.
4. **The three states may differ only in the tested spec text.** No code
   changes, no other documents, no leftover scratch. Verify it: the diff between
   the worktrees touches `specs/` and nothing else.
5. Each run is a **fresh, isolated agent session**: no conversation carryover,
   no memory of other runs — the task prompt and the worktree, nothing else.
   Save the full transcript, the resulting diff, and the artifacts of every run
   before any judging happens.

The main working tree is never touched by this protocol — every condition lives
in its own worktree, so there is nothing to restore when the experiment ends.

If the environment cannot provide this — no worktrees, sessions that share
context, no way to freeze the task — do not approximate silently: go to
*Degraded mode*.

## Runs

- **N = 3 fresh isolated runs per condition** (9 total at the default). A fresh
  run is a new session that has never seen another run; re-asking inside the
  same conversation is one run, not two.
- Follow the pre-registered order (default: interleaved). Record the order as
  actually executed.
- A run that fails for environmental reasons (tooling broke, worktree corrupted)
  is recorded as failed and **replaced with a new fresh run** — it never
  disappears from the record.

## Transcript verification — opened vs merely present

For every run, walk the transcript and classify each spec in scope:

| Mark | Meaning | Evidence required |
|------|---------|-------------------|
| **opened** | The agent actually read it | An explicit read/open tool call targeting that path in the transcript |
| **used** | Its content shaped the work | Its statements quoted, paraphrased, or visibly followed in reasoning or output |
| **merely present** | It sat in the tree, contributing nothing | No read call, no use |

- "Opened" is proven by the transcript's own tool calls — **not** by the agent's
  later claims about what it consulted. A claimed read with no matching tool
  call counts as *merely present*.
- This feeds the summary table: a document **never opened across all A runs**,
  while those runs succeeded, is weak deletion evidence — for *this* task.
  Record the caveat honestly: never opened today is evidence, not proof of
  uselessness tomorrow.

## Blind judging

1. Build one judge packet per run: the run's diff and artifacts, with
   **provenance stripped** — branch and worktree names, SHAs, commit messages,
   timestamps, file metadata, and any notes or labels that could reveal the
   condition.
2. Shuffle the packets, assign neutral IDs (`run-01` … `run-09`), and keep the
   ID → condition mapping private until all scores are recorded.
3. Score each packet with the pre-registered rubric. The judge sees packets
   only — never the mapping.
4. **Judge strength — record which one was used:**
   - **Cross-model (stronger):** a different model judges, when the environment
     can route one. Record which model.
   - **Self-blind (weaker, must be labeled):** the same agent judges in a fresh
     session that never saw the runs, given only the shuffled packets and no
     provenance. Weaker because writing style leaks identity; the report
     carries the label.
5. Lock the scores, then unblind. Judging performed after unblinding is not
   blind.

## Summary table

One table, every run, no exceptions:

| Condition | Spec bytes | Never-opened docs | Judge scores (all N) | Median | Task checks |
|-----------|-----------:|-------------------|----------------------|-------:|-------------|
| A — current | before | n | s, s, s | m | pass/fail per run |
| B — compacted | after | n | s, s, s | m | pass/fail per run |
| C — baseline | 0 | — | s, s, s | m | pass/fail per run |

Under the table: bytes before → after for the compacted scope, the judge mode
actually used (cross-model / self-blind), and the run order as executed.

## Decision

Execute the pre-registered rule mechanically. Default: **accept the deletion iff
`median(B) ≥ median(A) − margin` and `median(B) ≥ median(C) + margin`**;
everything else — including ties, missing runs, and degraded judging — restores
the text (recategorize as INTENT, per Phase 4).

The rule is executed, not negotiated. If the outcome is unwelcome, the options
are: restore (default), or pre-register a *new* experiment and re-run from
scratch. Never re-cut the rule to fit the numbers already on the table.

The decision and the full table become the ablation evidence in the Phase 5
batch presentation.

## Degraded mode — validation deferred

When the environment cannot isolate — no worktrees, sessions that share context,
no fresh judge, no way to run the task N times — the experiment does not shrink
into an approximation. It stops:

1. State **"validation deferred"** explicitly, naming what could not be
   performed: isolation, blindness, N, the task itself.
2. Fall back to the Phase 4 quick ablation and reasoned judgment — labeled as
   judgment, never as empirical validation.
3. A partial result (N = 1, unblind judging, shared sessions) is recorded as
   **degraded** and may never back an "empirically validated" claim.

A missing number is a finding. Fabricating it is the one failure mode this
protocol exists to prevent.
