# Modes and sources

This file covers the conditional branches: bootstrapping from an existing
question (`question_source = bootstrap`), seed repos (`repo_style: seed`), and
existing-repo derived questions (`mode = existing-repo`). Read the branch that
applies; the core rules, milestone design, and iterative construction in
SKILL.md still hold for all of them.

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
   repo still gets sanitized history per **Sanitized history** in SKILL.md.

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
  **Iterative construction** in SKILL.md).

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
