# Results

## What It Is

The neutral object every run emits — same shape whether an LLM session or
the headless runner executed the steps. SiteMapper *returns* it; the caller
routes it (a file, a tracker, a wiki) — the framework is sink-agnostic.

Key fields (`schema/result.yaml`):

- `status` — `passed` (all assertions held) / `failed` (ran to completion,
  ≥1 assertion failed) / `error` (could not complete)
- `assertions[]` — one entry per assert step: expected, actual, pass
- `captures` — values read from the UI, keyed by the step's capture name
- `fingerprints` — per-page drift verdicts from the watch
  ([Watch & repair](features-watch-and-repair))
- `failure` — on `error`: the exact step, the locator **as tried**, resolved
  variables, actual URL/title, a screenshot path — everything repair needs
  without re-exploring

## Why It Matters

- One contract means one consumer story: CI, the dashboard, a future
  scheduler all read the same object.
- The failure block turns "it broke" into a repairable fact.
- **Records**: a run worth keeping becomes
  `results/<workflow>.<YYYY-MM-DD>.md` beside its workflow. Only records
  **committed to the repo** are linked from generated views — a link must
  resolve in every clone, not just where the run happened. What is worth
  committing: evidence (a reviewed `verified` run, a reproduced bug), never
  routine green runs.

## Bindings

- `schema/result.yaml` (the contract), `docs/INTERFACE.md` (who consumes it)
- Emitting: `/test`, or `python scripts/run.py <workflow> --json --record`
- Retention rules: `docs/MAINTENANCE.md`
