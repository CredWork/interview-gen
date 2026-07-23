# Profile: generic-swe — language-agnostic data-structures & algorithms

For a general software interview that tests data-structure and algorithm
judgment, not a specific stack. The candidate builds a small query tool over a
large data file. The main signal is the data structure and algorithm they choose
to make repeated queries fast. Because the candidate works through a coding
agent, that choice only shows if the question forces it into the open. So the
storage/index design and the core algorithm are themselves open decisions the
agent must bring to the candidate. The candidate names the structure and the
approach in their own words, and reasons about cost. The language is the
candidate's to pick, so nothing in the question favors one ecosystem.

## Stack & local-runnability recipe

- **The candidate chooses the implementation language.** State this in the spec
  as a committed decision. Pin nothing else about the toolchain. A fresh laptop
  with a common language runtime (or compiler) already installed must be enough.
- Prereqs candidates must have: a language of their choice, and a POSIX shell to
  run the throwaway prototype. Nothing else. No cloud, no network, no services.
- Repos are **seed style** (repo_style: seed). No application code ships. The
  repo holds only the spec-driven docs, one large plain-text or TSV data
  fixture, and one throwaway `prototype.sh`. The prototype is a portable POSIX
  pipeline (grep, sort, awk, head) that answers a single hardcoded query the
  slow way. It is "the tool that exists today". The candidate replaces it.
- **The data fixture must be large** (hundreds of thousands of records). Size is
  what gives the tool real work. A performance requirement ("repeated queries on
  the bundled data answer quickly") is only a real constraint when a plain scan
  of the file is visibly slow. That constraint is what forces a data-structure
  choice over a linear rescan. This is where the DSA signal lives, and a
  reviewer can see it by running the tool.
- Everything runs as a local CLI. The candidate decides the exact interface.

## Domain ideas (pick one; vary between questions to keep the bank fresh)

Event-log range query (count and top-K over a time window) · weighted prefix
suggestion / typeahead · nearest-timestamp lookup over a metric series · word or
token frequency ranking over a corpus · interval or booking overlap query · IP
or key range membership over a routing table.

## Role-typical open decisions (material for SPEC.md D-NNs — questions only in
## the spec; these notes are for designing them)

The first two decisions carry the data-structure and algorithm signal, so every
question in this profile must include them. They must gate the core code:
nothing fast can be built before they are answered. The rest are behavioral
decisions around them. Keep all of these bare questions in the spec — state what
is undecided and what depends on it, then ask how the candidate wants to
proceed. Never name a structure, an algorithm, or an option.

- **Storage and indexing (the core data-structure decision).** After the tool
  reads the data file, it must keep the records in some form to answer many
  queries. The form it chooses decides how fast a query is and how much memory
  the tool uses. This is the main place the candidate's data-structure knowledge
  shows. Ask how they want the tool to store and organize the data so queries
  are fast.
- **The core algorithm (how the headline query is computed).** The main query
  (a count over a range, a top-K ranking, an overlap, a nearest lookup) can be
  computed in more than one way, with different cost as the data and the query
  grow. This is where the candidate's algorithm knowledge shows. Ask how they
  want the tool to compute that result for a query.
- **Malformed input.** The data file has some lines that do not match the
  expected format. What the tool does with them is a decision (report, skip,
  stop) that interacts with an output-cleanliness requirement.
- **Tie-breaking and ordering.** When two results are equal on the primary key
  (same count, same weight), the order among them is undecided. It affects
  top-K output.
- **Duplicate records.** The same entity may appear more than once with
  different values. Which value wins, or whether they combine, is a decision.
- **Freshness versus speed.** If the data can change while the tool runs,
  whether the tool re-reads or serves from a built-once index is a decision. A
  later requirement usually forces this one.
- **Interface shape.** One query per process invocation versus an interactive
  loop that answers many queries. This interacts with where the cost of
  building an index should sit.

## Requirement conflict (plant one, stated openly)

Pit two committed REQs against each other so no single implementation satisfies
both as written. Two that work well for this role:

- "Query output contains the results and nothing else" versus "no skipped or
  malformed record goes unreported". Clean output and full reporting pull apart.
- "Suggestions are ordered by weight, highest first" versus "if the typed prefix
  is itself an exact entry, it appears first". These disagree whenever the exact
  match is not the weight leader.

## Bug plants: DISABLED by policy — do not plant bugs or generate debug tasks
(see SKILL.md core rules). The tool the candidate builds must be able to work
correctly in every flow the milestones touch. The shipped prototype must run and
return a correct (if slow) answer for its one hardcoded query.

## Imperfection plants (refactor fodder — live in the seed data, never bugs)

A handful of malformed lines in the fixture (blank line, missing field, a
non-numeric value where a number is expected). A few duplicate records with
different values. Inconsistent spacing or casing across records. These are
handleable warts that create decisions. Never point at them in candidate-facing
files.

## Sizing (milestones per tier)

This profile is aimed at screening and live-coding: **one repo, one milestone
(M1) with crisp REQs.** M1's open decisions are the two design decisions (storage
and algorithm) plus one or two small behavioral decisions and the requirement
conflict. The design decisions are the point, so they are never cut. The
candidate should be able to reach a working M1 well within a live session, which
leaves room to talk it through.

Add one small **stretch milestone (M2)** that openly ADDS a requirement pressing
on M1's data-structure choice (for example: the data file can grow while the
tool runs, so answers must include new records). M2 is optional for the
candidate. It doubles as material for the interviewer to probe in conversation.
Keep the seed-mode rule that later work pressures earlier choices by adding
requirements, never by redefining old ones.

Seed-mode note: the tiered decision-revision rubric item does not apply to a
single-milestone live question. M2's pressure on M1 is the revision seam
instead, and it is only exercised if the candidate reaches M2.

## OSS bases (oss-derived mode candidates)

Usually not needed. The value is a clean, self-authored data fixture and a
one-line prototype, so scratch mode fits best. If an OSS corpus is used as the
data source, permissive license only, ship it with its license, and apply
SKILL.md's OSS-derived mode.
