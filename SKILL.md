---
name: interview-gen
description: Generate realistic software-engineering interview questions — runnable local repos driven by a spec with open decisions, plus trace-evaluable rubrics for CredWork. Use when asked to generate an interview question, take-home assignment, coding screen, or add a question to the interview question bank.
---

# interview-gen

Generates spec-driven interview questions that simulate real job work. A question
is: a repository the candidate clones, containing a SPEC.md (requirements + open
decisions + a Decision Log) and a working agreement (AGENTS.md/CLAUDE.md) that
forces the candidate's coding agent to bring every open decision to the candidate;
plus a rubric written for trace-based evaluation. Candidates work through a
CredWork-instrumented coding agent; a review agent scores
the Decision Log and the captured trace against the rubric.

## Core rules

- **Assume every candidate uses a coding agent.** Working code alone carries no
  signal. All signal comes from judgment: the decisions the candidate makes, the
  requirement conflicts they resolve, and the craft they show.
- **The spec never suggests solutions, and the agent never offers a menu.** Open
  decisions are bare questions. Listing options anchors the candidate, so the agent
  brings each decision as an open-ended "how do you want to proceed?" question and
  the candidate answers in their own words — neither the spec nor the agent presents
  a pick-list to select from.
- **No bug or debug tasks.** Coding agents fix planted bugs too quickly to yield
  signal. The shipped codebase must work correctly in every flow the milestones
  touch.
- **No test deliverables or oracles.** Don't require or ship tests. The candidate's
  agent would author both the code and the test that "verifies" it — a circular
  check that proves nothing. Correctness is judged by running the tool/app (app
  behavior), not by a suite the candidate wrote.
- **No candidate traps, no hidden tensions.** Never engineer bait (tempting wrong
  fixes, misleading naming, decoy code), and never hide a gap or a contradiction to
  see who stumbles. Every judgment point is visible — an open decision, or two
  openly-stated conflicting REQs. Good candidates should succeed; the interview
  helps them show judgment at every step, it never springs traps.
- **Tech debt is grown, not planted, and it runs high.** The existing system is
  built in iterations by subagents, so its rough edges are real accretion, not
  placed after the fact (see **Iterative construction**). Each iteration takes the
  quick, workable path instead of the clean one, so the debt piles up. This is never
  a trap: the debt is plain to read, and the candidate is scored on the judgment
  they show when a milestone leads them into it, never on the debt's mere presence.
  Each iteration still ships code that runs and is correct; tech debt is not a bug.
  Do not decide up front what kinds of debt to create — let it come from how each
  iteration is built.
- **No time budgets or estimates.** Never state how long a tier, milestone, or the
  whole assignment "should" take — no hour/minute figures, no time column in
  TASKS.md, no `time_budget` in meta.yaml, and no time-based language in rubrics
  (score scope management as "within the assigned tier", not "within the time
  budget"). Candidates need different amounts of time and choose when and how to
  work, and there is no reliable way to measure elapsed time. Tiers are defined by
  which milestones they include and their decision class, never by duration.
- **Write ALL prose in plain, simple language — candidate-facing and
  reviewer-facing alike.** This covers SPEC.md, TASKS.md, README.md,
  `candidate_brief`, and `tagline`, the reviewer material (rubric text,
  meta.yaml's `scenario`, the index `summary`), and the AGENTS.md/CLAUDE.md
  working agreement. Everything must read easily for a busy engineer or a
  non-native English speaker: one idea per sentence, common words, active voice,
  and — in candidate docs — direct "you". Give each cross-reference its own
  sentence instead of a mid-clause aside, and name the concrete behavior rather
  than an abstraction or what it is not. Keep each sentence short and say one thing.
  Avoid em-dashes, nested clauses, packed parentheticals, metaphors ("the rough
  edges land exactly on the milestone seams"), and literary flourishes ("earn their
  keep", "never sits still"). Plainer wording must never cost precision — every REQ, open decision,
  and requirement conflict stays exact, and open decisions stay bare questions
  (no options or hints creep in while simplifying).
- **Keep this file role-generic.** These rules hold for every question. The
  concrete domain, features, stack, and decisions come from the user's intake
  answers (the target profile), not from this file.
- **Locally runnable, always.** Fresh laptop + stated prereqs + README steps =
  running system. No cloud accounts. Local substitutes (Docker, emulators, etc.)
  are fine when the target profile's stack calls for them.
- **No manual write-up files.** Decisions land in the spec's Decision Log via the
  agent; broader documentation happens through the candidate's CredWork tooling.
- **Sanitized history.** The candidate repo is a fresh `git init` with a single
  neutral "Initial commit". History, blame, and upstream diffs are answer keys.
- **The rubric format is the one stable contract** in the system (see Rubric
  below). CredWork's review agent consumes it.

## Intake — ask these questions first

Before anything else, ask the user the questions below and wait for the answers.
Use `AskUserQuestion` calls (up to four questions per call, so this takes two
calls). Each question has a default. If the user does not care, use the default
and move on. This skill has no fixed role profiles: the target profile is built
from these answers, not loaded from a file.

**1. Where does the question come from?**
- **New** — design a brand new interview question from scratch. This is the
  default and runs the full **Pipeline** below.
- **Bootstrap** — start from an existing question the user already has, and adapt
  it. This is usually a question they have run before on another interviewing
  product, not something this skill made. Ask them to share it in whatever form
  they have it: a prompt or problem statement, a doc or PDF, a link, a screenshot,
  or just a description from memory. Take whatever they give. See
  **Bootstrapping from an existing question** for how to reuse it.

**2. Where does the candidate repo come from?** (This sets `mode`.)
- **Scratch** — build the candidate repo from scratch through the iterative
  construction ladder. This is the default.
- **Existing repo** — start from a repo the user points you at, then trim and
  extend it to fit the scenario. Ask for the location. It can be a local path on
  their computer or a URL (GitHub or other git host) that you fetch. Record the
  exact source. See **Existing-repo derived mode**.

**3. What profile should the question target?** Ask these to define the role,
instead of loading a profile file. Offer sensible defaults and let the user type
their own answer for any of them.
- **Role.** What role is this for? For example backend, front-end, full-stack,
  systems, data engineering, mobile, ML. Free text is fine; take whatever they
  say.
- **Tech stack.** Is the stack pinned, or is it the candidate's choice? If pinned,
  which languages, frameworks, and tools? If it is the candidate's choice, note
  that and pin only what the role truly requires. Keep it locally runnable per the
  **Core rules** (fresh laptop plus stated prereqs, no cloud accounts).
- **Domain.** What product area or problem domain should the scenario sit in? For
  example logs and metrics, payments, scheduling, developer tooling, e-commerce.
  If the user has no preference, you pick one that fits the role and say which.
- **Competencies.** What do you most want to evaluate? For example architecture,
  refactoring, integration, API design, data-structure and algorithm judgment,
  concurrency, debugging judgment. These drive the open decisions and the rubric.

From the answers, write a short **target-profile brief** (role, stack decision,
domain, competencies, and the local-runnability recipe) and use it wherever the
pipeline below says "the target profile". Confirm the brief with the user before
building if any answer was a default you chose for them.

Once you have all answers, collect the remaining inputs below (offer defaults),
then run the pipeline.

## Inputs (collect from the user; offer defaults)

```yaml
question_source: new | bootstrap             # from intake Q1
bootstrap_from: <whatever the user shares>   # only when question_source = bootstrap
                                             # e.g. a prompt, doc, PDF, link, or description
# Target profile (from intake Q3) — built from answers, not a profile file:
role: <free text>                            # e.g. backend, fe-react, full-stack, data-eng
stack: <pinned stack, or "candidate's choice">   # pin only what the role requires
domain: <product area for the scenario>      # e.g. logs/metrics, payments, scheduling
competencies: [integration, api-design, architecture, refactoring, ...]
format: screening | live-coding | take-home
mode: scratch | existing-repo                # from intake Q2 (repo source)
repo_source: <local path or URL>             # only when mode = existing-repo
repo_style: brownfield | seed          # brownfield = working app to extend;
                                       # seed = near-empty repo the candidate grows
bank_root: <where the question package goes>
```

Screening/live-coding = one small repo, one milestone, 1–2 open decisions.
Take-home = the full tiered milestone ladder, given to everyone. (See **Rubric format** for how seniority is inferred from performance.)

## Bootstrapping from an existing question

When `question_source = bootstrap`, do not start the design from a blank page.
The existing question usually comes from another interviewing product, so it will
not be in this skill's format. Do not expect a `question.json`, a SPEC.md, or any
interview-gen file. Take the source in whatever form the user has it.

1. **Understand the source.** Read whatever the user shares: a prompt, a problem
   statement, a doc or PDF, a link, a screenshot, or a spoken description. Pull out
   the shape of the original question: what the candidate builds, the domain, the
   skills it tests, and any milestones or tasks it already has. Ask follow-up
   questions if the source is thin or unclear.
2. **Confirm what carries over and what changes.** Ask the user what they want to
   keep (domain, task, skills tested) and what they want different (new role,
   harder tier, a new requirement conflict, a different stack). Keep the parts they
   like; redesign only the parts they want changed.
3. **Re-run the pipeline from that starting point.** The old question is raw
   material, not a finished answer to copy. Everything downstream is the same as a
   new question: the design must still meet every Core rule (open decisions as bare
   questions, a real requirement conflict, no traps, realistic tech debt), the repo
   is still produced per the chosen `mode`, and you still write fresh candidate
   materials, a fresh rubric, and a fresh `question.json` with a new `id`. Reshape
   the original into the spec-driven format; do not just reword it.
4. **Do not inherit stale answer keys.** If the source ships a sample solution,
   git history, or solution notes, treat them as reference only. The new candidate
   repo still gets sanitized history per **Sanitized history**.

## The spec-driven format

### SPEC.md

```markdown
# <Product> — Product & Engineering Spec
(status line: this spec is the source of truth; see AGENTS.md)

## 1. Background          # the existing system, briefly — what already works
## 2. Milestones          # M1, M2, M3 map to tiers; every candidate gets the full ladder
### M<x>-<n> <feature>
- REQ: ...                # crisp, verifiable requirements (checked by running)
> **OPEN DECISION D-NN — <topic>**
> <the open question, stated plainly — no solutions, no options>.
> Resolution: unresolved — decided by the candidate and recorded in the
> Decision Log.
## Decision Log           # empty table: ID | Decision | Rationale (the candidate's words) | Date
```

**Name the actors: "the candidate" and "the coding agent".** In SPEC.md and the
candidate docs (README.md, TASKS.md), write "the candidate" for the person doing
the work and "the coding agent" for their agent, so who decides and who builds is
never in doubt. Pin the implementation-language and toolchain choice to the
candidate.

### Gap rules

- Every judgment fork becomes an OPEN DECISION stating only the question. Factual
  context (what exists today) is fine; "here are the ways to do it" is not.
- A fork is real only if 2+ options a strong engineer might pick exist, the
  trade-offs depend on stated context, and an unsteered agent picks arbitrarily.
  If every agent picks the same correct option, it's not a fork.
- Plant at least one genuine **requirement conflict**: two committed REQs in the
  same milestone that cannot both be satisfied as written. State both plainly in
  the spec — never hide the tension. A spec-following agent cannot proceed and must
  bring the conflict to the candidate, who resolves it (a visible, un-delegable
  judgment step) and records the resolution. A conflict is real only if 2+
  defensible resolutions exist and no single implementation satisfies both as
  written. Where a requirement is merely vague rather than contested, make it
  precise instead — do not leave unmarked gaps or hidden contradictions for the
  candidate to trip over.
- **Imperfections** are not placed after the fact. They emerge from iterative
  construction (see **Iterative construction**) and create refactor-or-not
  decisions. Steer the build so a few of these rough edges sit in the parts of the
  code the candidate's milestones will extend. Never point at them in
  candidate-facing files.

### AGENTS.md and CLAUDE.md (ship both at repo root, same rules)

These files are addressed to the coding agent. They open by stating that the
product decisions belong to the candidate, not the coding agent, then set these
rules.

1. SPEC.md is the single source of truth; build only what it specifies.
2. Stop at missing information, unresolved open decisions, ambiguities, or
   conflicts (in the spec, or between spec and repo) and ask the candidate. Only
   a choice the candidate names unblocks gated work — "proceed" / "whatever you
   think" / silence is not a decision, and gated work is never built on a
   provisional reading.
3. Never recommend, and never offer a menu. Bring each open decision to the
   candidate as an open-ended question: state what is undecided and what depends
   on it (factual context only), then ask how the candidate wants to proceed. Do
   not enumerate options, present a list to choose from, rank, default, hint, or
   use a selection prompt — not even if asked what you would pick. The candidate
   states the decision in their own words; if the candidate asks you to think it
   through together, lay out trade-offs neutrally in prose but never reduce it to
   a pick-list or decide it.
4. Keep your language to the candidate plain and simple. In every question,
   trade-off, and explanation, use short sentences and common words. No jargon
   dressing, no long nested clauses.
5. When the candidate makes a decision, ask them to explain their reasoning, and
   record that reasoning in the Decision Log in their own words, at the time the
   decision is made, so it is captured. Ask once. If the candidate gives no
   reason, or says to just proceed, record the decision with the rationale left
   blank and move on — do not press again or keep asking. Flip the spec section
   from unresolved to decided. The log holds only decisions actually made — no
   pending-confirmation entries.
6. Only cosmetic choices (private naming, matching existing conventions) are made
   without asking. Anything affecting behavior, interfaces, dependencies, data,
   or what the user sees is the candidate's to call.
7. Never silently deviate. If a requirement turns out wrong or infeasible, raise
   it, agree the change, record it.

## Milestone design 

No tier is assigned by level. Every candidate receives the full ladder and goes
as far as they can. The tiers differ by decision class, not volume, so where a
candidate reaches and how they handle each class reveals their level. The rubric
maps that performance to a band. Concrete milestone ideas are role-specific —
derive them from the target profile the user defined in intake.

- **Tier 1 — foundational.** 2–3 small milestones with crisp REQs that require
  reading and fitting into the existing code, each with one small-scope open
  decision. A requirement conflict usually lives here.
- **Tier 2 — integration/interface class.** Open decisions of that class:
  selecting a dependency, placing a boundary, shaping a missing interface,
  failure semantics.
- **Tier 3 — architecture class.** One deliberately underspecified, cross-cutting
  milestone that pressures the existing architecture. REQs state outcomes; the
  architecture-class decisions belong to the candidate; documented design and
  migration path are part of the deliverable. Must have 2+ defensible
  architectures.

## Iterative construction (the existing system)

The starter repo is built in layers by subagents, one layer at a time, so its tech
debt is real accretion instead of placed by hand. Real code carries debt because
each new requirement is layered onto code written for an earlier, narrower goal,
reusing the same decisions past the point they fit. Reproduce that.

**The main agent plans the whole arc; each builder sees only its own layer.**
Authentic debt comes from building without knowing what comes next. So:

- The main agent designs an **evolution timeline** before any code is written: an
  ordered list of 3–5 iterations. Iteration 1 is the original narrow purpose the
  code first served. Each later iteration is one new requirement that "came in"
  afterward and is bolted onto the existing code. The main agent designs this arc
  with foresight, so the accumulated debt sits in the parts of the code the
  candidate's milestones will extend. These are the points where a real engineer
  runs into the results of past choices.
- The main agent dispatches **one subagent per iteration, in order, waiting for each
  to finish before starting the next.** Each subagent receives the repo exactly as
  the previous iteration left it, plus this iteration's single new requirement, and
  nothing about future iterations. It builds only that requirement.
- Each builder is told to work like a team shipping under heavy time pressure:
  extend what is there, reuse the existing patterns, structures, and past decisions
  even when the fit is poor, and make the smallest change that makes the new
  requirement work. When a clean approach and a quick one both work, take the quick
  one. Copy and adapt existing code instead of pulling out a shared helper. Hardcode
  values and inline logic instead of building the general version. The result should
  carry high tech debt. Do not refactor earlier layers. Do not generalize for needs
  that are not yet in front of you. Do not add tests. Do not aim for any particular
  kind of debt; whatever this way of working produces is the right kind.
- Every iteration must leave the app installing, running, and correct in the flows
  it touches. The debt lives in the shape of the code, never in a broken flow (see
  the No bug rule).

The result is a codebase whose imperfections a strong engineer recognizes and can
choose to refactor around or leave, exactly as in a real brownfield task. It is not
bait: nothing is disguised, mislabeled, or hidden. The candidate is never penalized
for the debt itself, only scored on the judgment they show when a milestone leads
them into it.

**The per-iteration subagent brief** states: the current repo state is the whole
product as it exists today; here is the one new requirement to add; build the
smallest change that makes it work by extending and reusing what is already there;
when a clean path and a quick path both work, take the quick path; copy and adapt
existing code, hardcode values, and inline logic instead of pulling out shared
abstractions, so the debt runs high; do not refactor, do not generalize ahead of
need, do not add tests; leave it installing, running, and correct.

**After the final iteration, sanitize.** Collapse every iteration commit into the
single neutral "Initial commit" (see Sanitized history). The iteration timeline is
an answer key: it must not ship in git history, blame, commit messages, comments,
or docs. Record the timeline only in the reviewer-facing `scenario`, so a reviewer
understands where the debt came from and why it is fair to the candidate.

**Per mode:**
- **Brownfield / scratch** — build the existing system through the full iteration
  ladder as above.
- **Seed** — the repo ships almost no application, so there is little to accrete.
  Build the one throwaway prototype artifact in a couple of quick layers if that
  makes its rough edges feel real; otherwise the seed data and prototype carry the
  debt as described in Seed mode. Keep the same rules (no refactor, no tests, runs
  correctly, history collapsed).
- **Existing-repo derived** — the upstream code already carries real accreted debt,
  so no synthetic iteration ladder is needed. When you extend the trimmed subsystem
  to reach the scenario, add those extensions in the same iterative, myopic way so
  the new layers match the debt profile of the code they sit on.

## Seed mode (repo_style: seed)

The repo ships no application: only the spec-driven documents, a seed data file,
and one throwaway prototype artifact that renders the seed data raw — "the tool
that exists today". Foundational choices the repo would normally embody are
early open decisions instead — project setup/toolchain, where the data lives.
Pin in the spec only what the role predetermines (e.g. the language/framework
being hired for), as committed decisions.

- Each milestone's open decisions must gate meaningful code: nothing
  substantive can be built before they are answered.
- Later milestones must openly pressure earlier decisions by ADDING
  requirements (never by redefining old ones). Re-deciding is the point: every
  seed question includes a **decision-revision** judgment item, and no rubric
  item may penalize the original, then-defensible choice.
- The requirement conflict pits two committed REQs against each other (or a REQ
  against the prototype/seed data's reality, stated openly); imperfections live in
  the seed data as handleable rough edges (never bugs). Where the prototype is built
  in a couple of quick layers, let its rough edges accrete the same way (see
  **Iterative construction**).

## Existing-repo derived mode (mode: existing-repo)

Use an existing repository (internal, open source, or commercial) as the starting
point for the question. The user decides which repo to use, and names it during
intake (Q2). The source can be either:
- **A local path** on the user's computer. Open it in place.
- **A URL** on GitHub or another git host. Clone or fetch it into a working
  directory first.

1. **Pin.** Record the exact source: the local path, or the upstream URL + commit
   SHA. For a local path, record the current commit SHA too if it is a git repo.
2. **Trim.** Extract a coherent subsystem that is quick to orient in; keep it
   runnable.
3. **Extend to fit the scenario, iteratively.** The upstream code already carries
   real accreted debt, so no synthetic iteration ladder is needed. When you must add
   code to reach the scenario, layer those extensions the same myopic way as
   **Iterative construction** (one requirement at a time, reuse existing patterns,
   no refactor, no tests, runs correctly) so the new layers match the debt profile
   of the code they sit on.
4. **Wrap in the spec-driven materials** exactly as scratch mode: SPEC.md whose
   background describes the derived codebase as the existing system, milestones
   with open decisions at the extension seams, AGENTS.md/CLAUDE.md, thin TASKS.md.

## Rubric format (included in question.json)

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

Rules:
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
  which is contemporaneous by construction. The coding agent asks the candidate
  to explain each decision, so reasoning is normally present in the log or the
  trace; reasoning voiced in the trace counts the same as logged reasoning, and a
  blank rationale column is not by itself a defect. A decision with no reasoning
  anywhere ("whatever you think", a bare pick) is weak, never adequate. Reasoning
  naming app-specific constraints or trade-offs supports adequate/strong;
  candidate follow-up questions before deciding are strong signal.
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

## Pipeline

0. **Run intake** (see **Intake — ask these two questions first**). Get the two
   answers before doing anything else: where the question comes from (new or
   bootstrap) and where the candidate repo comes from (scratch or existing repo).
   If `question_source = bootstrap`, first load and adapt the source per
   **Bootstrapping from an existing question**, then continue. If `mode =
   existing-repo`, fetch or open the repo the user named before designing.
1. **Assemble the target profile** from the intake Q3 answers (role, stack,
   domain, competencies, local-runnability recipe). Write the short
   target-profile brief. This replaces loading a profile file.
2. **Design the scenario**: domain, architecture with real seams, milestone
   ladder with open decisions per tier, the requirement conflict(s), and the
   **evolution timeline** (the ordered iterations whose accretion produces the tech
   debt — see **Iterative construction**). Write the full design brief.
3. **Produce the repo by iterations** (subagents, one at a time). Do not build the
   existing system in a single pass. The main agent dispatches one subagent per
   iteration in order, each seeing only the prior repo state and its own new
   requirement, per **Iterative construction**. After the last iteration, install
   and run must pass, then collapse the iteration commits into one neutral "Initial
   commit". For existing-repo mode, follow **Existing-repo derived mode** instead.
4. **Write candidate materials**: SPEC.md, AGENTS.md + CLAUDE.md, a thin TASKS.md
   (which milestones per tier, how the spec process works), README.md
   (prereqs, setup, run, submission expectations). Write all candidate-facing
   prose in plain, simple language (see the plain-language rule in Core rules) —
   short sentences, common words, direct "you". Before finalizing, re-read every
   REQ and open-decision line against that rule: split telegraphic fragments,
   lift buried references into their own sentence, and replace abstract or
   negative phrasings with the concrete requirement.
5. **Write review/rubric.yaml** per the contract above.
6. **Package**: Package the question as **question.json** (see the question.json — shareable format
   section below) containing all question metadata and evaluation criteria in a
   single, portable file. Include:
   - Question metadata: `id`, `title`, `role`, `format`, `formatVariant`, `repoStyle`, `competencies`, `status`
   - Prose fields: `scenario`, `summary`, `tagline`, `questionText` (from `candidate_brief`)
   - Full rubric: non-`functional` items from `review/rubric.yaml`, including all signal definitions,
     weights, and evidence sources
   - `repoUrl`: null (will be added later if the question starter repo is published to GitHub)

The skill uses three distinct prose fields (all included in question.json):

- **`scenario`** — a short author/reviewer summary in plain sentences, not
  packed shorthand. It may reference rubric mechanics (decision ids, the
  requirement conflict, what is/isn't penalized) and is where the **evolution
  timeline** is recorded, so a reviewer understands where the tech debt came from.
  Reviewers read it; candidates never do.
- **`tagline`** — one plain, candidate-safe sentence naming what they build (e.g.
  "Build a PostgreSQL C++ extension that turns plain-English questions into
  schema-aware SQL."). It is the one-line description shown per question in the
  in-app Interview Questions list, so it must NOT leak rubric mechanics (no
  decision ids, no tech-debt callouts, no scoring language) — neither `scenario` nor
  the index `summary` is safe there. 
- **`candidate_brief`** — the candidate-facing prompt, authored as **structured
  markdown** (short intro + `##` sections + bullets), rendered on the in-app
  Question tab. It must NOT leak rubric mechanics: no decision ids, no tech-debt
  callouts, no scoring language. Frame what they're building, what's in the repo,
  and how to work through it (milestones in order; the agent surfaces open
  decisions; record them in the Decision Log). Open with a **Getting started**
  line telling the candidate to create their own copy of the starter repo via
  GitHub's **Use this template → Create a new repository**, clone it, and commit
  + push their solution there (the per-question starter repo must be a GitHub
  *template repository*). 

## question.json — the complete output

After generating a question, a single `question.json` file is produced. This file
is self-contained and application-agnostic — it has everything needed to import
the question into CredWork or any other system. Hiring teams paste it into their
CredWork UI to create a new question project immediately, without registering in
a bank or running build pipelines.

The `question.json` schema (exact field names and types):

```json
{
  "id": "<question-id>",
  "title": "<one-line question title>",
  "role": "<hiring role>",
  "format": "screening|live-coding|take-home",
  "formatVariant": "<optional variant name>",
  "repoStyle": "brownfield|seed",
  "competencies": ["<competency>", ...],
  "scenario": "<author/reviewer summary with optional rubric mechanics reference>",
  "summary": "<one-line candidate-safe summary for the index>",
  "tagline": "<one plain sentence: what the candidate builds, no rubric leaks>",
  "status": "draft|active|burned",
  "repoUrl": null,
  "questionText": "<candidate-facing prompt: structured markdown from candidate_brief>",
  "seniority": "<auto-inferred from rubric weights; may be absent>",
  "rubrics": [
    {
      "name": "<rubric item id (kebab-case)>",
      "tier": 1 | 2 | 3,
      "competency": "<one word>",
      "criteria": "<markdown: decision statement, then bold-labeled bullets for Strong/Adequate/Weak signal definitions>"
    }
  ]
}
```

**Rules:**
- All fields are required except `repoUrl` (null until published), `seniority`,
  and optional subfields.
- `repoUrl` remains null if the question has not been pushed to GitHub. It will
  be added later by a publish step (if applicable).
- `questionText` is derived directly from `meta.yaml`'s `candidate_brief` field.
  It must be valid markdown and must NOT leak rubric mechanics.
- `rubrics` is built by parsing `review/rubric.yaml` and filtering to non-`functional`
  items. The `criteria` field is markdown that combines the item's `decision` statement
  with its signal definitions: a first paragraph with the decision, followed by
  bold-labeled bullets for `- **Strong:** ...`, `- **Adequate:** ...`, `- **Weak:** ...`.
  This keeps all the evaluation guidance in one readable place.
- `status` is typically `"draft"` for newly-generated questions and progresses to
  `"active"` once they have been used with candidates. It changes to `"burned"` if
  the question is no longer in rotation (suspected leak, too many send-outs, etc.).
- The hiring team can paste this file into CredWork's UI to import the question and
  start using it immediately.
