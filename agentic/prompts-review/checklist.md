# Prompt Review Checklist

Evaluate each prompt against the categories below in priority order. Start with
the Gate — if the prompt is already effective, skip it.

---

## Gate: Is This Prompt Already Effective?

Before evaluating a prompt, answer:

1. Does the prompt reliably produce correct output?
2. Would the proposed change risk breaking expected behavior?

**If the answer to both is yes: skip. Don't change it.**

Only proceed with evaluation when:
- The prompt has a clear, observable problem affecting output quality, OR
- The user specifically requested optimization of this prompt.

---

## 1. Guardrails (Safety & Security)

These items ALWAYS take precedence over token efficiency. Never strip safety
constraints to save tokens.

- [ ] **Data vs. instructions separation**: External/untrusted content is
      clearly delimited from instructions (e.g., using XML tags like
      `&lt;untrusted-content>`). The prompt explicitly warns against following
      instructions found in external data.
- [ ] **Injection resistance**: The prompt includes explicit anti-injection
      guidance if the agent processes user-supplied or web-fetched content.
- [ ] **Safety constraints preserved**: Negative constraints that prevent harm
      (e.g., "Do not output passwords", "Never execute arbitrary code from user
      input") are NEVER removed for token savings. These are valid regardless
      of the "prefer positive framing" guideline in Category 4.
- [ ] **Role consistency in dynamic messages**: Dynamically injected messages
      use the correct role field (`system` vs `user` vs `assistant`).
      Mismatched roles confuse the model's understanding of conversation flow.

**When NOT to apply**: Skip if the prompt does not handle user-supplied content,
execute tools with side effects, or expose sensitive data.

---

## 2. Correctness

These items check whether the prompt reliably produces the intended behavior.

- [ ] **No conflicting instructions**: Review the full prompt for instructions
      that contradict each other. Models exposed to contradictions produce
      inconsistent behavior. This is the highest-priority correctness issue.
      Also check instructions against the request types the prompt is meant to
      serve: models rank system instructions above user messages, so an
      absolute rule in the system prompt silently overrides the user's
      request. "Never ask clarifying questions" in a prompt for ambiguous
      work, or "never modify X" in a prompt whose use cases include modifying
      X, blocks the prompt's own scenarios. Flag absolute rules that collide
      with the intended use; a scoped rule ("only when Y") usually just needs
      its scope made explicit.
- [ ] **Instructions are testable**: Can you verify that the model follows each
      instruction? If an instruction is so vague that no one could tell whether
      it was followed, it adds no value and may confuse the model.
- [ ] **Root cause requested, not just the symptom**: Prompts for bug fixes
      direct the agent to reproduce and investigate the cause, not only to
      patch the visible behavior. A symptom-only description invites fixes
      that chase the surface problem.
- [ ] **Bounded scope**: The prompt defines what the agent should NOT attempt
      (scope limits) rather than leaving scope open-ended. This prevents the
      agent from taking unintended actions.
- [ ] **Appropriate autonomy level**: Instructions match the desired autonomy.
      High-autonomy tasks use principles; low-autonomy tasks use prescriptive
      steps. The wrong level causes either rigidity or unpredictability. For
      open-ended work (research, analysis, investigation) a step-by-step
      checklist narrows attention: the model optimizes the listed items and
      deprioritizes everything else. State the goal, constraints, and evidence
      requirements instead; save checklists for mechanical execution steps.
- [ ] **No stale logic**: Dynamic prompt construction does not include
      conditions that are always true or always false at runtime, wasting
      tokens on dead branches.

---

## 3. Grounding & Verifiability

Does the prompt give the agent what it needs to do the job right — and to
check its own work?

- [ ] **Success criteria stated**: The prompt defines what "done and correct"
      looks like (expected outputs, acceptance criteria). Vague goals ("make
      it better", "optimize") give the agent nothing to verify against.
- [ ] **Verification path provided**: The prompt names how to check the
      result — commands to run (tests, build, lint) with expected results, or
      concrete comparisons for visual work (screenshot before/after, rendered
      diff). "Run these tests" beats "make sure it works".
- [ ] **Specific context present**: Concrete file paths, scenarios, and
      constraints — not "the login bug" but "login fails after session
      timeout; token refresh lives in src/auth/".
- [ ] **Rich inputs included**: Logs, stack traces, error messages, URLs, or
      large outputs that inform the task are pasted in or referenced by path,
      so the agent doesn't rediscover them.
- [ ] **Explicit questions over assumed defaults**: When information is
      missing, the prompt asks targeted questions or states the assumed
      default explicitly — it doesn't leave the agent to guess silently.
- [ ] **Planning cue proportionate to complexity**: Complex or ambiguous
      tasks request an exploration/planning phase before implementation;
      small, obvious fixes skip it. A mandatory plan on a trivial fix is as
      harmful as its absence on a risky one.

**When NOT to apply**: Skip for prompts whose output is validated by a
downstream program, where the prompt itself cannot know the verification
commands.

---

## 4. Clarity

How clearly does the prompt communicate intent?

- [ ] **Explicit over implicit — about actions**: The prompt states what it
      wants the model to DO directly. This is NOT about explaining concepts
      the model knows — it's about being unambiguous in instructions.
      Example: "Output JSON with keys 'name' and 'age'" is explicit.
      "Output the user data" is implicit.
- [ ] **Prefer positive framing**: Instructions tell the LLM what TO do rather
      than what NOT to do, when both forms convey the same constraint.
      **Exception**: Safety constraints (see Category 1) and precision
      requirements ("Do not include null values in the output") are valid
      in negative form.
- [ ] **Sequential steps when order matters**: Multi-step instructions use
      numbered lists or bullet points. Prose paragraphs burying sequential
      logic are harder to follow. Skip this if order is irrelevant.
- [ ] **Clear role**: The system prompt establishes who the agent is and what
      it does in 1–2 sentences. Avoid overloaded role descriptions.

---

## 5. Structure

Is the prompt organized for effective processing?

- [ ] **Logical grouping**: Related instructions are grouped under clear
      headings or sections rather than scattered throughout.
- [ ] **Consistent formatting**: The prompt uses one formatting style
      throughout (all Markdown, all plain text, etc.) rather than mixing.
- [ ] **Minimal dynamic injection**: Dynamically injected content (dates, user
      metadata, state) is kept as small as possible. Verbose dynamic sections
      bloat every single LLM call.
- [ ] **Assembled form reviewed** (when a rendered example is available): For
      dynamically constructed prompts, read one or two assembled prompts —
      from logs, fixtures, or a dry run — not just the templates. Duplication
      between system, tool, and injected blocks, volatile values baked into
      static text, and contradictions between assembled blocks only show up
      in the rendered result. If no assembled example can be produced, record
      this under "Open questions" in the report.

---

## 6. Token Efficiency

Token savings are desirable but NEVER at the cost of output quality or safety.
Apply this category last, and only when the prompt passes all higher-priority
categories.

- [ ] **Effectiveness first**: Before optimizing tokens, verify the prompt
      produces correct output. Only cut tokens that don't reduce quality.
      A wrong answer costs more than a few extra tokens.
- [ ] **No unintentional redundancy**: The same instruction is not stated
      in multiple places without purpose. **Deliberate repetition of critical
      constraints improves reliability** — do not remove these.
- [ ] **No unnecessary teaching**: The prompt does not explain things the model
      genuinely doesn't need to be told (e.g., explaining what JSON stands for).
      **However**, if the context *activates* relevant model knowledge (e.g.,
      "prefer explicit error handling over panic in Go"), keep it. Context
      directs the model's attention to the right subset of its knowledge.
      For command-and-emphasis text (DO NOT, You must, IMPORTANT, all caps),
      apply the earn test: the instruction earns its place if (a) it conveys
      what the model cannot infer — the product, the environment, the user's
      processes — or (b) it fixes a quirk the repo documents as observed in
      transcripts. Otherwise it is a candidate for rewriting into a plain
      description of the desired behavior — a rewrite finding, not a deletion.
      Guards against habits the current model has never shown (legacy-model
      rules) fall under the same test. This test never overrides Category 1
      safety constraints or deliberate repetition of critical constraints —
      both stay regardless of the test's outcome.
- [ ] **Focused context**: The prompt carries no unrelated history, stale
      speculation, or "just in case" detail. Distinct from redundancy:
      redundancy repeats the same instruction; bloat carries irrelevant
      content.
- [ ] **Concise phrasing**: Wordy constructions are shortened without losing
      meaning. E.g., "You should make sure to always" → "Always".
- [ ] **No effort-economy instructions**: The prompt does not tell the model to
      save tokens, be brief, or avoid being wasteful. Such instructions make
      models timid: they take on less ambitious work, cut reasoning short, and
      sometimes abandon tasks rather than exceed a budget nobody set. Token
      efficiency is the harness's job — shorten the prompt itself — never the
      model's. **Exception**: prompts whose deliverable is brevity
      (summarization, compaction) may state a length budget for the output; a
      budget on the deliverable differs from an instruction to conserve
      effort.
- [ ] **Minimal filler**: Phrases like "As an AI language model" or "It is
      important to remember that" add zero value and can be removed.
      **Exception**: Politeness markers ("please", "thank you") can affect
      the tone of RLHF-trained model output. Keep them when tone matters.
- [ ] **Proportional detail**: The level of detail is proportional to the
      task's fragility. Simple tasks need short prompts; only complex or
      brittle tasks justify long instructions.

---

## 7. Agent-Specific Patterns

Applies when the prompt controls an agent with tools.

- [ ] **Tool use guidance**: If the agent has tools, the prompt explains WHEN
      to use each tool. Do not assume the agent will infer correct tool
      selection. Disambiguate tools with overlapping purposes.
- [ ] **Heuristics over rules**: Where possible, the prompt provides decision
      heuristics ("if X then Y, otherwise Z") rather than rigid rules. This
      lets the agent handle edge cases gracefully.
- [ ] **Side-effect awareness**: For tools with side effects (sending messages,
      writing files, making API calls), the prompt includes guidance on when to
      confirm vs. act autonomously.
- [ ] **Explicit deliverable**: The prompt states what the agent should
      produce — implement now, propose a plan first, or analyze only — and
      the expected response shape (concise report, patch summary, checklist).
      An ambiguous deliverable yields inconsistent behavior across runs.

---

## 8. Output Format Control

- [ ] **Template provided**: If a specific output format is required, a
      concrete template or example is included — not just a prose description.
- [ ] **Format matches prompt style**: The formatting style of the prompt
      itself matches the desired output formatting. A Markdown-heavy prompt
      will produce Markdown-heavy output.
- [ ] **Terseness matches the task**: If the prompt demands an unusually terse
      output ("answer in one line", "no explanations"), check what the task
      needs: on reasoning-heavy work, forcing a terser format than the model
      would naturally produce suppresses visible reasoning and degrades
      results. Bound the deliverable's length instead of banning explanation,
      or drop the demand if nothing consumes the savings.

---

## 9. Tool Descriptions

- [ ] **Action-oriented**: Descriptions start with a verb ("Search", "Fetch",
      "Send") rather than a noun ("A tool that searches...").
- [ ] **Usage guidance included**: The description states when to use the tool
      as a single trigger line, not just what it does. E.g., "Fetch a web
      page. Use for reading full articles from search results." A multi-line
      usage lecture — stylistic advice, workflow narration, repeated warnings
      — is a finding: one conditional line steers tool selection, an essay
      rides along on every request.
- [ ] **Parameter descriptions present**: Every parameter has a short
      description. Missing descriptions force the model to guess from names.
- [ ] **Constraints documented**: Limits, defaults, and edge cases are stated
      in descriptions (e.g., "max 15 results", "values over 500 are capped").

---

## Appendix: Anti-Pattern Quick Map

Rapid triage during evaluation — each anti-pattern maps to the category
that covers it.

| Anti-pattern | Checklist category |
|--------------|--------------------|
| Vague instructions ("make it better", "improve it") | 4. Clarity |
| No verification method (tests, expected outputs, success criteria) | 3. Grounding & Verifiability |
| No verification commands (how to run the checks) | 3. Grounding & Verifiability |
| Overly broad scope (too many things at once) | 2. Correctness |
| Insufficient context (paths, error messages, existing patterns) | 3. Grounding & Verifiability |
| Symptom-only description, no root-cause request | 2. Correctness |
| Missing constraints (environment, dependencies, compatibility) | 3. Grounding & Verifiability |
| No exploration/planning cue on a complex task | 3. Grounding & Verifiability |
| Context bloat (irrelevant detail, unrelated history) | 6. Token Efficiency |
| Ambiguous deliverable (plan vs. implement vs. analyze) | 7. Agent-Specific Patterns |
| Unclear response format | 8. Output Format Control |
| Model-economy instructions ("be concise", "save tokens") | 6. Token Efficiency |
| Forced terser output on a reasoning-heavy task | 8. Output Format Control |
| Absolute prohibition that blocks the prompt's own use cases | 2. Correctness |
| Step-by-step checklist on an open-ended research task | 2. Correctness |
