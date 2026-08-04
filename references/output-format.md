# Output format — prose fields and question.json

This file covers packaging (pipeline step 6): the three authored prose fields and
the single `question.json` file that is the skill's complete output.

## The three prose fields

The skill authors three distinct prose fields. All are assembled into
`question.json`.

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
  line telling the candidate to clone their copy, set up CredWork's
  instrumentation inside the folder of the repo they cloned by following the
  instructions below, and do their work there. Do not hardcode a clone URL in the
  brief; it comes from the question's `repoUrl`.

## Packaging (pipeline step 6)

Package the question as **question.json** (schema below) containing all question
metadata and evaluation criteria in a single, portable file. Include:
- Question metadata: `id`, `title`, `role`, `format`, `formatVariant`, `repoStyle`, `competencies`, `status`
- Prose fields: `scenario`, `summary`, `tagline`, `questionText` (from `candidate_brief`)
- Full rubric: non-`functional` items from `review/rubric.yaml`, including all signal definitions,
  weights, and evidence sources
- `repoUrl`: null (added once the repo is published to GitHub)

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

### Rules

- All fields are required except `repoUrl` (null until published), `seniority`,
  and optional subfields.
- `repoUrl` is `null` until the repo is published to GitHub, then it is added.
- `questionText` is derived directly from the `candidate_brief` prose field.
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
