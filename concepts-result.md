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
- **Records**: a recorded run is one folder in the **runs store**, outside the
  tree and outside every repository: the record (who, what, which tier, which
  machine, when, how long to keep), the full result, the snapshot captures as
  the pre-state of a mutating workflow, the evidence. Nothing a run wrote is
  ever committed; the generated views link no run. A folder lives one day unless
  its project says longer, and a page that cites the run (by its id) is what
  keeps it. The machine's name in every run id keeps two users' runs apart, so
  a sync copies folders and never merges them.

## Bindings

- `schema/result.yaml` (the contract), `schema/run.yaml` (the record),
  `docs/interface.md` (who consumes it)
- Emitting: `/test`, or `python scripts/run.py <workflow> --json --record`; a
  `rollback: snapshot` workflow is recorded always
- Where the store is (beside the lib's tree in a shared data tree, or inside
  it): `scripts/tree.py`, `--runs`
- Retention rules: `docs/tools/jobs.md` → Runs retention
