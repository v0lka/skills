# Enforcement Migration — Worked Examples

**Load condition:** read this file when composing Phase 2 migrations or Phase 3
replacement lines for a document type you have not compacted before — the
chain generalizes, but the shape of a good result differs per document type.
For the rubric itself and the procedure, the main skill file is enough.

Worked before/after examples for the Phase 2 (migrate the enforceable) and
Phase 3 (compress the prose) procedures. Every example follows the same chain:

```
statement found in the spec
  → rubric category (with atomization if the statement is compound)
  → enforcement artifact KIND — never a named tool
  → the compressed line that replaces the prose, pointing at a stable identifier
```

Artifacts are named by **kind** — test, architectural / import test, shared
schema/type definition, structural script — because the concrete mechanism is
decided by the host project's stack. Names like `retries-cap-at-three` below
are stable identifiers of artifacts (test names, definition names, script
names), not tool choices. Pointers name artifacts by identifier and suite,
never by line number; verify the named artifact exists before writing the
pointer.

Every example marks what is **removed** and what **remains** in its place —
that pairing is the contract of a compaction: nothing disappears without
either an artifact or a surviving line taking over its job.

---

## 1. Domain README — behavior invariant → test

Domain READMEs are a domain's entry point; bloat concentrates in `Invariants`
and `Configuration`, which accumulate one restated behavior per feature.

Spec: `specs/domains/scheduler/README.md`, Invariants section.

**Before:**

````markdown
## Invariants

- Failed jobs are retried at most 3 times with exponential backoff (1s, 2s, 4s).
  Retries are idempotent because the billing provider charges per successful
  call, not per attempt — a retried job must never be billed twice.
- After the final failed attempt, the job moves to the `dead` state and emits
  a `job.dead` event so on-call tooling can page on queue poisoning.
````

**Chain** — the first bullet is compound; atomize before categorizing:

| Atom | Category | Artifact kind | Result |
|------|----------|---------------|--------|
| "retried at most 3 times with exponential backoff (1s, 2s, 4s)" | ENFORCABLE (behavior) | Test — added to the project's existing scheduler suite, named `retries-cap-at-three` | Pointer line (below); the constants live in the test's assertions |
| "a retried job must never be billed twice" | ENFORCABLE (behavior) | Test — `retry-bills-once` | Pointer line (below) |
| "because the billing provider charges per successful call, not per attempt" | INTENT — no machine checks a rationale | — | Stays, compressed |
| "moves to the `dead` state and emits a `job.dead` event" | ENFORCABLE (behavior) | Test — `dead-job-emits-event` | Pointer line (below) |
| "so on-call tooling can page on queue poisoning" | INTENT | — | Stays, compressed |

Each test is proven the Phase 2 way: it passes on the current code, then a
violating variant is constructed (temporarily raise the retry cap, remove the
idempotence guard, drop the event emission), the test fails, the code is
restored.

**After:**

````markdown
## Invariants

- Failed jobs retry at most 3 times with exponential backoff, then move to
  `dead` and emit `job.dead` (on-call pages on that event — the
  queue-poisoning signal) — enforced by `retries-cap-at-three` and
  `dead-job-emits-event` (scheduler suite).
- A retried job is billed at most once — enforced by `retry-bills-once`
  (scheduler suite). Why: the billing provider charges per successful call,
  not per attempt ([ADR-007](../decisions/007-retry-semantics.md)).
````

**Removed → remains:** the backoff schedule and the retry count moved into
the tests' assertions — the pointer line is what stands in their place; the
two whys were compressed into clauses, not deleted. The section itself
survives: compaction removes statements, never sections.

*Where else a Domain README concentrates ENFORCABLE statements:*
`Configuration` (defaults and valid ranges → tests), `Flow` step detail
(each numbered step asserting an observable outcome → one test).

---

## 2. Domain Detail — behavior rule → test, pseudocode → deletion

Detail files carry the deepest duplication: `Behavior` sections grow state
machines, decision tables, and pseudocode that restate the component's code.

Spec: `specs/domains/scheduler/worker.md`, Behavior section.

**Before:**

````markdown
## Behavior

The worker picks a queued job, validates its payload, and executes it.

```text
QUEUED → RUNNING → (success) → DONE
              ↘ (failure, attempts < 3) → QUEUED
              ↘ (failure, attempts = 3) → DEAD
```

Payloads larger than 1 MiB are rejected with `payload_too_large` before the
job enters the queue; oversized jobs are never retried.

Pseudocode of the dispatch loop:

```
loop:
  job := queue.pop()
  if size(job) > 1 MiB → reject(job, "payload_too_large"); continue
  result := handler(job)
  if failed(result):
    attempts(job) := attempts(job) + 1
    if attempts(job) >= 3 → move(job, DEAD)
    else → requeue(job, backoff(attempts(job)))
```
````

**Chain:**

| Statement | Category | Artifact kind | Result |
|-----------|----------|---------------|--------|
| "Payloads larger than 1 MiB are rejected with `payload_too_large` … never retried" | ENFORCABLE (behavior) | Test — `oversize-rejects-without-retry` (worker suite) | Pointer line (below) |
| State-transition counts (failure at attempts = 3 → DEAD) | ENFORCABLE (behavior) | None written — `retries-cap-at-three` from the domain README already covers it. **Search for existing enforcement first** | Point at the existing test |
| The pseudocode block | DUPLICATES_CODE — restates the dispatch loop the code already states | None — deletion | Key Files already routes to the loop's file |
| The ASCII state machine | INTENT — the transitions are enforced, the picture carries the machine's shape | — | Stays |

**After:**

````markdown
## Behavior

The worker picks a queued job, validates its payload, and executes it.

```text
QUEUED → RUNNING → (success) → DONE
              ↘ (failure, attempts < 3) → QUEUED
              ↘ (failure, attempts = 3) → DEAD
```

- Payloads larger than 1 MiB are rejected with `payload_too_large` and
  never retried — enforced by `oversize-rejects-without-retry` (worker suite).
- Transition counts are enforced by `retries-cap-at-three` (scheduler suite).
````

**Removed → remains:** the pseudocode block is gone — the code itself plus
the Key Files entry (protected navigation) do its job; the diagram stays
because it conveys the machine's shape, which no single test conveys. The
transition counts already had enforcement, so the compaction only *points* at
it instead of writing a second artifact.

*Where else a Domain Detail concentrates ENFORCABLE statements:* `Error
Handling` mapping tables (error kind → wrapped form → one test per row);
decision tables (one test per row that asserts an observable outcome).

---

## 3. Contract — payload shape → shared schema/type definition

Contracts are where ENFORCABLE statements are densest and cheapest to
migrate: one interface shape, checked at both ends of the boundary.

Spec: `specs/contracts/api-scheduler.md`, Data Flow Across Boundary and Error
Propagation sections.

**Before:**

````markdown
## Data Flow Across Boundary

Every event the API consumes from the scheduler carries `job_id`, `state`,
and `attempt`. `state` is one of `queued`, `running`, `dead`. Events are
emitted on state change only — the API polls nothing.

## Error Propagation

Errors crossing this boundary are wrapped by the consumer side; the upstream
error code is preserved verbatim in `cause` so support can trace a failure to
the scheduler without unwrapping layers.

## Breaking Change Checklist

If you change the event payload, you MUST also update the API client and the
audit-log consumer — both parse every field.
````

**Chain:**

| Statement | Category | Artifact kind | Result |
|-----------|----------|---------------|--------|
| "Every event … carries `job_id`, `state`, `attempt`; `state` is one of `queued`, `running`, `dead`" | ENFORCABLE (contract) | **Shared schema/type definition** — one definition of the event payload, placed where both sides of the boundary already import shared definitions; both import it, so a mismatched change fails both sides | Pointer line (below) |
| "the upstream error code is preserved verbatim in `cause`" | ENFORCABLE (contract) | Same kind — the error envelope joins the shared definitions | Pointer line |
| "Events are emitted on state change only — the API polls nothing" | ENFORCABLE (behavior at the boundary) | Test — `events-only-on-state-change` (contract suite) | Pointer line |
| "so support can trace a failure … without unwrapping layers" | INTENT | — | Stays, compressed |

Proving a shared definition differs from proving a test: the definition *is*
the enforcement, and it works only if consumed. Proof = confirm both sides of
the boundary actually import it (a definition nothing imports guards nothing),
then construct the violating variant — remove a field from one side's
construction of the payload and watch the project's checks fail on the
mismatch.

**After:**

````markdown
## Data Flow Across Boundary

Events flow scheduler → API on state change only — the API polls nothing —
enforced by `events-only-on-state-change` (contract suite). Payload shape
(fields, `state` values) and the error envelope (`cause` carries the upstream
code verbatim, so support can trace failures without unwrapping layers) are
defined once in the shared `scheduler-event` definition, imported by both
sides — see Key Files.

## Error Propagation

Errors are wrapped by the consumer side; the envelope rule is enforced by
the shared `scheduler-event` definition.

## Breaking Change Checklist

If you change the event payload, you MUST also update the API client and the
audit-log consumer. The shared `scheduler-event` definition makes this
checklist mechanical: both consumers import it, so a payload change fails
their checks until they are updated.
````

**Removed → remains:** the field-by-field payload listing and the error-code
rule moved into the shared definition — the pointer plus the Key Files path
stand in their place; the direction statement, the no-polling rule, and the
support-trace why remain. The Breaking Change Checklist survives, and its
strongest enforcement is the shared definition itself.

*Where else a Contract concentrates ENFORCABLE statements:* the `Interfaces`
table's signature columns (enforced by the definitions they describe — a
**contested** deletion: keep the interface names, `Consumed By`, and
`Purpose` columns, ablate the signature duplication per Phase 4);
`Initialization` wiring order (→ test).

---

## 4. Architecture — layer boundary → import test

Architecture specs state rules about the whole tree at once — the
highest-leverage ENFORCABLE statements in the system.

Spec: `specs/architecture/layers.md`, Invariants and Anti-Patterns sections.

**Before:**

````markdown
## Invariants

- Dependencies point inward: CLI → application → domain. The domain layer
  imports nothing from any outer layer — no application, CLI, or adapter
  types appear in a domain import. This keeps the business logic testable
  without standing up the outer layers.

## Anti-Patterns

- God modules that import every layer. They make the dependency direction
  meaningless and bypass review: every change touches every layer.
````

**Chain:**

| Statement | Category | Artifact kind | Result |
|-----------|----------|---------------|--------|
| "Dependencies point inward: CLI → application → domain" | ENFORCABLE (layer/import boundary) | **Architectural / import test** — walks the project's import graph and asserts the documented direction for every module pair; named `layer-import-direction` | Pointer line (below) |
| "no application, CLI, or adapter types appear in a domain import" | Restatement of the same rule — merge the atoms | (covered by the same test) | Merged into the pointer line |
| "This keeps the business logic testable without standing up the outer layers" | INTENT | — | Stays |
| The anti-pattern's rule part (a module importing every layer) | ENFORCABLE — already covered by the same import test | (covered) | The Anti-Patterns entry gains the pointer |
| "bypass review: every change touches every layer" | INTENT | — | Stays |

Proof: add one forbidden import to a domain module (the violating variant),
watch `layer-import-direction` fail, revert.

**After:**

````markdown
## Invariants

- Dependencies point inward: CLI → application → domain; the domain imports
  nothing from any outer layer — enforced by `layer-import-direction`
  (architecture suite). The why: business logic stays testable without
  standing up the outer layers.

## Anti-Patterns

- God modules that import every layer — caught by `layer-import-direction`
  (architecture suite). They make the dependency direction meaningless and
  bypass review: every change touches every layer.
````

**Removed → remains:** the restated "no outer types in a domain import" atom
merged into the single pointer line; the why and the anti-pattern's reasoning
stay. `Context` sections are intent by construction — they explain why the
rules exist, and compaction never touches them beyond wording.

---

## Counter-example — navigation is protected, do not delete

The trap: Key Files is usually the *largest* block in a domain README — the
biggest single byte win visible in the inventory. It is also the map, and it
is NAVIGATION: never removed, never compressed, byte-for-byte.

Spec: `specs/domains/scheduler/README.md`.

**The temptation** — an inventory row that marks navigation as deletable:

```text
Key Files (12 of 40 lines) — candidate: DELETE
  - src/core/router — route resolution       (Flow mentions routing)
  - src/worker/dispatch — dispatch loop      (Behavior covers it)
Related Specs (3 links) — candidate: MERGE into one line
```

**The correction:**

```text
Key Files          → NAVIGATION → protected, byte-for-byte
Related Specs      → NAVIGATION → protected, byte-for-byte
INDEX.md rows      → NAVIGATION → protected, byte-for-byte
Cross-references   → NAVIGATION → protected, byte-for-byte
```

"Flow mentions routing" is exactly backwards: the Flow prose is the territory
description (compressible), and the Key Files entry is the route to it
(protected). Compact the description of the territory — never the routes
through it. Nothing here is deleted, so nothing has to replace it; the bytes
the map costs are the price of everything else being deletable.

The one legitimate action on navigation: a stale path (the file moved, the
target spec was removed) is a finding for `vibespec-check`
(PATH_MISSING / CROSS_REF_BROKEN) — report it, do not repair it in passing,
and never delete an entry to make the section shorter.

---

## Immunity case — an ADR stays byte-for-byte

The scenario: `specs/decisions/007-retry-semantics.md` sits next to the
domain README migrated in example 1, and its Decision section states the same
retry cap.

````markdown
# ADR-007: Retry semantics for the scheduler

## Decision

The retry cap is 3 with exponential backoff.

## Alternatives Considered

- Fixed 2 retries — rejected: too few for transient billing-provider faults.
- Unlimited retries with jitter — rejected: cost grows unbounded during an
  outage; the cap bounds worst-case load.
````

The temptation: "the Decision duplicates the now-enforced invariant, and the
Alternatives are dead weight — compact the ADR too."

**The correction:** everything under `specs/decisions/` is HISTORICAL/ADR —
immune, byte-for-byte. The record of *why the cap is 3 and not 2* is precisely
the intent no test can carry; the rejected alternatives are the decision's
content, not duplication. Accepted ADRs are immutable by META rule regardless
— superseding requires a new ADR, never an edit.

What the migration did instead: the domain spec's pointer line names the
invariant's enforcement, and its why can cross-reference the ADR — example 1's
After does exactly that. *Adding* a navigation link is allowed; removing
record content is not.

The distinction to hold: the **invariant** (in the domain spec) migrated to
a test; the **decision record** (in the ADR) did not move. Only the ADR's
cross-references were verified.

---

## The spec system's own format rules → structural scripts

The cheapest high-coverage migrations in any vibespec tree are the format
rules META.md already states — each guards the whole tree, so one artifact
retires a check a human would otherwise repeat per spec. Three candidates,
drawn from the vibespec templates themselves:

### INDEX ↔ tree synchronization

- **Statement** (META.md, Update Protocol): "After adding or removing a spec
  file, update `INDEX.md`" — and the checklist row "INDEX.md reflects the
  current file set."
- **Category:** ENFORCABLE (format rule).
- **Artifact kind:** structural script — walk the `specs/` tree and the INDEX
  listing, assert the two sets match: every spec file listed, every listed
  file present. Named `index-sync`.
- **Proof:** create an unlisted file under `specs/` → fails; delete a listed
  file → fails; restore both.
- **Result line:** "After adding or removing a spec file, update `INDEX.md` —
  enforced by `index-sync` (spec structure script)."

### Cross-reference integrity

- **Statement** (META.md, Validation checklist): "Cross-references point to
  existing files" — plus the cross-reference format rules (relative paths
  from `specs/`, section anchors resolving).
- **Category:** ENFORCABLE (format rule).
- **Artifact kind:** structural script — extract every link target and
  section anchor from every spec, plus every Key Files code path, and assert
  each resolves on disk. Named `crossref-integrity`.
- **Proof:** rename a target file or break one anchor → fails.
- **Result line:** the checklist row gains "— enforced by `crossref-integrity`
  (spec structure script)".
- **Scope note:** this covers the *structural* half of a `vibespec-check`
  pass (PATH_MISSING, CROSS_REF_BROKEN) and none of its *content* drift
  (BEHAVIOR_DRIFT, TYPE_MISMATCH) — `vibespec-check` remains the detector
  there.

### META template conformance

- **Statement** (META.md, Validation checklist): "All sections from the
  template are present" — for every spec, per its document type.
- **Category:** ENFORCABLE (format rule).
- **Artifact kind:** structural script — determine each spec's document type
  from its location (`domains/*/README.md` → Domain README,
  `domains/*/<name>.md` → Domain Detail, `contracts/*` → Contract,
  `architecture/*` → Architecture, `decisions/NNN-slug.md` → ADR), then
  compare its headings against the template's required sections in order.
  Named `template-conformance`.
- **Proof:** delete the Invariants section from one spec → fails.
- **Result line:** "Templates are enforced by `template-conformance` (spec
  structure script)" — placed once, next to the templates in META.md.
- **Gotcha:** the script must derive its expected sections *from META.md
  itself* (parse the template blocks), never hardcode a second copy —
  otherwise script and META drift apart, and the script starts enforcing a
  stale template.

Structural scripts live in the project's code (never under `specs/` — specs
describe, code enforces) and are wired into the same entry point that runs
the project's other checks.

---

## Where ENFORCABLE statements concentrate, by document type

| Document type | Bloat concentrates in | Typical artifact kinds | Always survives |
|---|---|---|---|
| Domain README | Invariants, Configuration, Flow step detail | Tests (behavior, config) | Key Files, Related Specs, Purpose, Extension Points |
| Domain Detail | Behavior prose, pseudocode, decision tables | Tests; deletion for pseudocode | Role, Key Files, state-machine diagrams, Related Specs |
| Contract | Payload field listings, error-envelope rules, interface signatures | Shared schema/type definitions; boundary tests | Boundary Rule, Breaking Change Checklist, Consumed By / Purpose columns |
| Architecture | Import rules stated as prose | Architectural / import tests | Context, diagrams, anti-pattern reasoning |
| META / INDEX | Format rules | Structural scripts | The templates themselves, every navigation row |
| decisions/ | — immune — | — | Everything, byte-for-byte |
