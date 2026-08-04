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

**Bundled files, loaded when the pipeline reaches them:**
- `references/modes.md` — bootstrapping from an existing question, seed mode, and
  existing-repo derived mode. Read the branch that applies.
- `references/rubric.md` — the rubric format and scoring guidance (pipeline step 5).
- `references/output-format.md` — the three prose fields and the `question.json`
  schema (pipeline step 6).
- `assets/SPEC.template.md` — the SPEC.md skeleton to copy.
- `assets/AGENTS.template.md` — the AGENTS.md/CLAUDE.md working-agreement text to ship.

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
  check that proves nothing. The candidate's work is judged by the decisions they
  make and how they leverage their coding agent, not by a suite the candidate
  wrote.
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
  the `scenario` field, the index `summary`), and the AGENTS.md/CLAUDE.md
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
- **The rubric format is the one stable contract** in the system (see
  `references/rubric.md`). CredWork's review agent consumes it.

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
  **Bootstrapping from an existing question** in `references/modes.md` for how to
  reuse it.

**2. Where does the candidate repo come from?** (This sets `mode`.)
- **Scratch** — build the candidate repo from scratch through the iterative
  construction ladder. This is the default.
- **Existing repo** — start from a repo the user points you at, then trim and
  extend it to fit the scenario. Ask for the location. It can be a local path on
  their computer or a URL (GitHub or other git host) that you fetch. Record the
  exact source. See **Existing-repo derived mode** in `references/modes.md`.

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
Take-home = the full tiered milestone ladder, given to everyone. (See
`references/rubric.md` for how seniority is inferred from performance.)

For `question_source = bootstrap`, `repo_style: seed`, or `mode = existing-repo`,
read the matching branch in `references/modes.md` before designing.

## The spec-driven format

### SPEC.md

Copy the skeleton in `assets/SPEC.template.md` and fill it in. Its shape:
Background (the existing system, briefly), Milestones (M1/M2/M3 mapping to tiers,
each `M<x>-<n>` with crisp REQs and OPEN DECISION blocks), and an empty Decision
Log table.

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

Ship both files at the repo root with the working-agreement text in
`assets/AGENTS.template.md`. Both files carry the same content. They are addressed
to the coding agent and open by stating that the product decisions belong to the
candidate, not the coding agent. The seven rules that follow keep the agent
stopping at open decisions, never offering a menu, and recording each decision in
the candidate's own words. Keep them verbatim unless the scenario needs a rule
sharpened.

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
  debt as described in **Seed mode** (`references/modes.md`). Keep the same rules
  (no refactor, no tests, runs correctly, history collapsed).
- **Existing-repo derived** — the upstream code already carries real accreted debt,
  so no synthetic iteration ladder is needed. When you extend the trimmed subsystem
  to reach the scenario, add those extensions in the same iterative, myopic way so
  the new layers match the debt profile of the code they sit on. See
  **Existing-repo derived mode** (`references/modes.md`).

## Pipeline

0. **Run intake** (see **Intake — ask these questions first**). Get all the
   answers before doing anything else: where the question comes from (new or
   bootstrap), where the candidate repo comes from (scratch or existing repo), and
   the target profile (Q3). If `question_source = bootstrap`, first load and adapt
   the source per **Bootstrapping from an existing question** in
   `references/modes.md`, then continue. If `mode = existing-repo`, fetch or open
   the repo the user named before designing.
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
   commit". For existing-repo mode, follow **Existing-repo derived mode** in
   `references/modes.md` instead.
4. **Write candidate materials**: SPEC.md (from `assets/SPEC.template.md`),
   AGENTS.md + CLAUDE.md (from `assets/AGENTS.template.md`), a thin TASKS.md
   (which milestones per tier, how the spec process works), README.md
   (prereqs, setup, run, submission expectations). Write all candidate-facing
   prose in plain, simple language (see the plain-language rule in Core rules) —
   short sentences, common words, direct "you". Before finalizing, re-read every
   REQ and open-decision line against that rule: split telegraphic fragments,
   lift buried references into their own sentence, and replace abstract or
   negative phrasings with the concrete requirement.
5. **Write review/rubric.yaml** per the contract in `references/rubric.md`.
6. **Package** the question as **question.json** per `references/output-format.md`,
   which defines the three prose fields (`scenario`, `tagline`, `candidate_brief`)
   and the full `question.json` schema. This single self-contained file is the
   skill's complete output; hiring teams paste it into CredWork to import the
   question.
