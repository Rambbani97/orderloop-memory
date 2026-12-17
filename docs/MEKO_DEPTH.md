# Decision traces & Meko depth evidence — OrderLoop Memory (Theme 2)

Judging criteria name four Meko depths beyond basic retrieval:
learning, artifacts, decision tracing, and blending structured
(Postgres-style) data into context. This page collects the evidence
for each, from the official runs and from Meko itself. Added during
the Dec 2026 polish; all numbers are from the official run records
in `results/` — no new experiment was run for this page.

## Decision tracing

- Only verified fixes were proposed to HITL; a human approved each fix before `memory_add`. Agents never self-approve.
- Distractor safety trace: in condition B, retrieval surfaced a look-alike memory on 5/9 distractor tickets (retrieval label `false_reuse`), yet `used_memory=false` in all 9 traces — the decision to abstain is visible per-ticket in `results/run-B*/run-B*.jsonl` (`m7_retrieval`, `used_memory`, `trace`).
- C6 trace pattern: agents repeatedly chose raw-report ops (`run_report`, `schedule_report`) that the mock rejects; retrieved memories reinforced the wrong procedure (B pass 1/9 vs A 4/9 on C6) — a negative decision trace we report rather than hide (see METHODOLOGY).

The decision-trace summary above is also recorded **inside Meko**:
conversation `936202b3c4744cedbbeba2309be76eb7`, message `ba10c2a0706766017884bf325141c887` (datapack `04533c57-f658-4d40-b784-9e3680cd59ec`), so another
agent reading the datapack context can trace why memory contains
what it contains.

## Token tracking in Meko

`track_token_usage` was called for the official runs of this
submission (model `gemini-3.5-flash-lite`, total 337,752 tokens,
recorded=true) under conversation `936202b3c4744cedbbeba2309be76eb7` — Meko's own counters now
reflect the run spend, alongside the exact LLM API usage fields in
`results/`.

## Artifacts

A run-summary artifact is stored as a Meko memory in datapack `04533c57-f658-4d40-b784-9e3680cd59ec`
(memory id `bc590c43-80bc-48f8-9f48-c3c1e3224def`, metadata type=run_artifact): headline numbers,
caveats, and a pointer to the full data in this repo. Chart artifacts
are in `docs/charts/polish-*.png`.

## Learning

HITL approve/reject decisions change what memory holds, and later
tickets measurably behave differently because of it — see the
decision traces above (Fraud: approver label corrections; Theme 2:
abstention after look-alike retrieval; Lean: hit rate tracking
approval timing). Rejected proposals never enter memory.

## Blending structured data

Structured operational metadata (per-ticket cluster, memory key,
difficulty, verified fix operations) is blended into the context as
a structured document (`ticket_metadata.md`, uploaded to the Lean
datapack KB on 18 Dec 2026; KB file count 12 → 13) so retrieval
returns structured rows alongside narrative KB passages and memories.
The same structured file ships in the Lean repo at
`data/structured/ticket_metadata.md`.
