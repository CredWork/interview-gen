# Working agreement (ship as both AGENTS.md and CLAUDE.md at repo root)

Both files carry the same content. They are addressed to the coding agent. They
open by stating that the product decisions belong to the candidate, not the
coding agent, then set these rules.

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
