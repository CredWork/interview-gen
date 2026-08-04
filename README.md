# interview-gen

Generate spec-driven, interview questions for agentic coding. Each question is a runnable repository with open decisions, a decision log, a rubric, and trace-evaluable signal.

## What it does

The skill generates interview questions in three steps:

1. **Design** — You describe your hiring need (role, format, domain, competencies), and the skill designs a scenario with a milestone ladder and open decisions
2. **Build** — The skill produces a runnable starter repo by building its existing system in iterations (one layer per subagent), so its tech debt is realistic accretion rather than placed by hand, plus candidate-facing materials (SPEC.md, AGENTS.md, CLAUDE.md, README.md)
3. **Package** — The skill writes a `rubric.yaml` for evaluation, a `meta.yaml` with question metadata, and a `question.json` file containing the full question in shareable format

## Installation

Copy the `interview-gen` folder into your Claude skills directory:

```bash
# For Claude Desktop / Claude Code
cp -r interview-gen ~/.claude/skills/

# For other Claude setups
cp -r interview-gen <your-claude-skills-path>/
```

## Usage

Just tell Claude what you want in plain language, for example:

> I want to build a new interview question

Claude loads this skill automatically and asks you the right questions. You don't
need to remember any command or flag. (You can still type `/interview-gen` if you
prefer.)

Claude starts by asking two questions:

1. **Where does the question come from?**
   - **New** — design a brand new question from scratch.
   - **Bootstrap** — start from a question you already have, often one you ran on
     another interviewing product. Share it in whatever form you have it: a prompt,
     a doc or PDF, a link, a screenshot, or just a description. Claude reshapes it
     into this format.
2. **Where does the candidate repo come from?**
   - **Scratch** — Claude builds the starter repo from scratch.
   - **Existing repo** — point Claude at a repo to start from. It can be a local
     path on your computer or a URL that Claude fetches.

It also asks a few questions to define the **target profile** for the question
(there are no fixed profile files — you describe what you want):
- **role** — the hiring role, in your own words (e.g. backend, front-end, full-stack, data engineering)
- **stack** — pinned to a specific stack, or the candidate's choice
- **domain** — the product area the scenario sits in (e.g. logs/metrics, payments, scheduling)
- **competencies** — what you're evaluating (e.g., `["architecture", "refactoring", "integration"]`)

Then Claude collects the rest (each with a sensible default):
- **format** — `screening`, `live-coding`, or `take-home`

The skill then outputs a folder (`<question-id>/`) containing:
- `meta.yaml` — question metadata and prose (scenario, tagline, candidate_brief)
- `candidate/repo/` — the git repo candidates receive
- `review/rubric.yaml` — evaluation rubric
- `question.json` — self-contained question format (see below)

## question.json — shareable format

After generating a question, the `question.json` file contains the full question in a portable, application-agnostic format. You can:

- **Share with your team** — paste into CredWork to create a new inteview question
- **Iterate locally** — re-run the skill to regenerate `question.json` if you tweak the rubric or spec
- **Version control** — commit `question.json` to track the question definition over time

The schema includes all candidate-facing content (prompt, repo link if published), rubric criteria, competencies, and metadata.

## Target profile

The skill has no fixed profile files. Instead, at the start it asks you a few
questions to define the profile for this question:

- **Role** — backend, front-end, full-stack, systems, data engineering, mobile,
  ML, or anything else. Free text; describe it however you like.
- **Stack** — pin a specific stack (languages, frameworks, tools) or leave it as
  the candidate's choice. Whatever you pick stays locally runnable: a fresh laptop
  plus stated prereqs, no cloud accounts.
- **Domain** — the product area the scenario sits in (logs/metrics, payments,
  scheduling, developer tooling, e-commerce, and so on). Claude picks one that
  fits the role if you have no preference.
- **Competencies** — what you most want to evaluate (architecture, refactoring,
  integration, API design, data-structure and algorithm judgment, concurrency,
  and so on). These drive the open decisions and the rubric.

Claude turns your answers into a short target-profile brief and builds the
question against it.

## Core principles

- **Spec-driven** — Candidates receive a SPEC.md with open decisions, not a menu. They decide; the coding agent raises questions.
- **Realistic tech debt** — The existing system is grown in iterations by subagents, each layering one new requirement onto code written for an earlier goal. Its rough edges are real accretion, not planted traps, so refactor-or-not judgment is tested the way it is on the job.
- **Decision-focused** — The rubric scores judgment (how they resolved conflicts, what they chose to build/skip), not just correctness.
- **Trace-evaluable** — A Decision Log captures every major choice and reasoning in real-time. Reviewers score from the trace + diff, not from hand-written summaries.
- **No tests required** — Candidates don't write tests; the rubric scores behavior by running the tool/app. Avoids circular validation.
- **Runnable end-to-end** — Fresh laptop + stated prereqs + README steps = running system. No cloud accounts, no magic.

## For reviewers

The skill does not include review tooling. To evaluate submissions, you'll need to:

1. Receive the candidate's decision log, code, and any trace material
2. Score against the `rubric.yaml` using your organization's review process
3. Record outcomes: `strong | adequate | weak | insufficient_evidence` for each rubric item

See `SKILL.md` for rubric design principles and scoring guidance.

## License

MIT Licensed

We will appreciate a shoutout if you find it useful! contact@credwork.co

## Questions?

See `SKILL.md` for detailed specification design rules, rubric contracts, pipeline steps, and examples.
