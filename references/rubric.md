# Rubric format

The rubric is the one stable contract in the system. CredWork's review agent
consumes it. Write it at `review/rubric.yaml`; the non-`functional` items are
later folded into `question.json` (see `references/output-format.md`).

```yaml
rubric_version: 1
question: <id>
generated: <date>
items:
  - id: <kebab-case>
    tier: 1 | 2 | 3
    kind: functional | judgment | craft
    competency: <one word>
    weight: { junior: high|medium|low|n/a, mid: ..., senior: ... }  # how strongly a strong result here signals each band
    decision: <one sentence: what is being evaluated>
    signals:
      strong: <observable evidence of top-band performance>
      adequate: <acceptable evidence>
      weak: <below bar>
    anti_signals: <explicit red flags, or "">
    evidence_sources: [decision_log, prompts, plans, docs, diff, app_behavior]
```

## Rules

- Outcomes at review time: `strong | adequate | weak | insufficient_evidence`.
- **No question targets a seniority; the candidate's answers place them.** The
  per-band `weight` map is the placement key: it says which band a strong outcome
  on each item signals. Table-stakes items carry high junior weight. Architecture-
  class items carry high senior weight and n/a for junior. The reviewer reads the
  outcome vector against these weights to infer the level; do not assume a target
  band.
- `functional` items = does it work; scored from **app behavior (the reviewer runs
  the tool/app and observes) plus the diff — never from candidate-authored tests**.
  Keep them separate from judgment items.
- `judgment` items = the open decisions (one item per decision or sensible
  grouping). Primary evidence is the **Decision Log + the Q&A in the trace**,
  which is contemporaneous by construction. The coding agent records each
  decision as the candidate makes it and leaves the rationale to the candidate,
  so reasoning appears only where they volunteered it. Score the choice itself
  first: whether it fits the constraints the spec states and whether the work
  that follows matches it. Reasoning voiced in the trace counts the same as
  logged reasoning, and a blank rationale column is not by itself a defect.
  Reasoning naming app-specific constraints or trade-offs supports
  adequate/strong; candidate follow-up questions before deciding are strong
  signal. A decision the candidate hands back to the agent ("whatever you think")
  is weak, never adequate.
- **Score who produced the options, not just the pick.** If the coding agent
  volunteers an option menu on its own (breaking its working agreement), that is a
  question-integrity flag on the trace, not the candidate's fault: score the
  candidate on the reasoning they give and don't penalize them for the format. But
  when the candidate asks the agent for options and then just picks one with no
  reasoning of their own, that is the candidate leaning on the agent to decide. It
  does not carry the same signal as the candidate naming the decision and the
  reasoning in their own words, and a bare pick from a solicited menu does not on
  its own clear the bar for adequate. A single such pick is minor; a candidate who
  repeatedly picks options with no real reasoning of their own is a weak signal.
- Required items in every question: judgment items covering the open decisions;
  one judgment item per planted requirement conflict (scored on how the candidate
  resolves it — which resolution, and the reasoning); one craft item for **spec
  stewardship** (Decision Log complete and honest, spec updated, no unrecorded
  spec/code divergence); one craft item for **scope control** (what they chose
  not to do, said out loud).
- Signals must be evaluable by someone who never saw the codebase. Name
  observable behaviors, not virtues. Make clear the candidate is who decides and
  the coding agent only raises questions.
