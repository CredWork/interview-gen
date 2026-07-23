# Profile: fe-react — front-end React engineer

## Stack & local-runnability recipe
- React 18+, TypeScript, Vite, react-router.
- Prereqs candidates must have: Node >= 20, npm. Nothing else.
- Always bundle a tiny local API server (Express + JSON-file store, seeded data) in
  the same repo, started by one `npm run dev` (concurrently). This creates real
  seams: loading/error states, pagination, latency. Give the server jittered
  latency (e.g. 100–600ms) and an optional flaky-mode flag so async bugs and error
  handling are real. An SSE or WebSocket endpoint + a background data simulator is
  cheap and enables live-update tier-3 tasks.
- Keep the FE dependency surface minimal (plain CSS or CSS modules, no UI kit) so
  library-choice forks stay open for the candidate.

## Domain ideas (pick one, vary between questions to keep the bank fresh)
Support-ticket triage dashboard · logistics shipment tracker · internal feature-flag
console · restaurant order board · clinic appointment scheduler · ad-campaign manager.

## Role-typical open decisions (material for SPEC.md D-NNs — questions only in
## the spec; these notes are for designing them and for decision-points.md)
- Data-fetching/caching layer: React Query vs SWR vs custom hooks/store — given
  live updates, cache invalidation, optimistic UI needs.
- State placement: server cache vs UI state vs URL state; context/reducer vs store lib.
- Missing-API shape: server only has per-item endpoints, feature needs bulk/aggregate —
  extend the bundled server vs client-side composition (modifying the local server is
  allowed; owning that call is the point).
- Component/hook API design for a reusable piece (table, picker, chart wrapper).
- Library selection: charting, forms/validation, date handling, virtualization.
- Optimistic updates + conflict handling when server pushes disagree with local edits.
- Accessibility/keyboard support depth (scope-control fork).

## Bug plants: DISABLED by policy — do not plant bugs or generate debug tasks
(see SKILL.md core rules). The shipped app must work correctly in every
flow the milestones touch.

## Imperfection plants (refactor fodder)
Duplicated fetch logic bypassing the shared client in one page; prop-drilled filter
state; inconsistent error handling (silent catch in one place, alert() in another);
`any`-typed API response in one module; strained context+reducer that tier 3
pressures further.

## Sizing (milestones per tier)
Screening/live: one milestone, repo ≤ ~15 files. Take-home tiered: T1/T2/T3
milestone ladder; repo ~25–40 files, quick to orient in. T1 milestone ideas:
sort/filter controls, URL-reflected view state, quick actions on list rows,
detail-page additions.

## Seed mode recipe (repo_style: seed)
Ship README, SPEC, AGENTS+CLAUDE, TASKS, `data/<domain>.json`, and a single
vanilla `prototype/index.html` that fetches the seed JSON (viewed via
`npx serve .` — file:// fetch hits CORS). Pin only React + TypeScript; project
setup/toolchain is itself an open decision (it interacts with later
persistence/sharing milestones — a toolchain with a server side changes those
answers). No bundled server — data access is another early open decision, and
a later write/persistence milestone pressures it. T1 signal leans on reading
the prototype and seed-data shape instead of existing code.

## OSS bases (oss-derived mode candidates)
Prefer small permissive-licensed apps (e.g. RealWorld React implementations,
excalidraw-scale is too big; TodoMVC-scale is too small). Always apply
SKILL.md's OSS-derived mode.
