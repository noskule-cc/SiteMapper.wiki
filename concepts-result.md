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
- `class` + `next` — what the outcome means for the map, and the one step
  that addresses it (see below). Additive: a caller that reads only
  `status` and the exit code keeps working
- `scripts` — per-step shape verdicts for `action: script` steps, the
  API-side twin of `fingerprints`

### Failure classes

| class | Means | Sets `trust: broken` |
|---|---|---|
| `ok` | passed or waiting, no drift | no |
| `input` | a parameter, persona, context or workflow name is wrong — or the arguments found no data (fixture replay passed) | no |
| `refused` | policy refused the run: deny, ask without consent, agentic mode, undeclared effect | no |
| `auth` | no session: missing or expired saved state, a missing secret, a rejected login | no |
| `drift` | the page or API is not what the map says: an element never appeared or could not be acted on, a table without the expected header or row, a field that reverts, a fingerprint mismatch, a script output shape mismatch — also on the login page | yes |
| `assert` | the run completed and an assertion failed | yes |
| `error` | anything outside the map: a script that exited non-zero, a network error, a closed or crashed browser | no |

The rule: **a run never downgrades trust for a failure the map did not
cause.** A run refused before its first step still prints a result with
`--json` (`status: error`, exit 2), so over MCP a missing parameter is an
`input` result, not a tool error.

### Fixture replay: drift, or no data?

A read-only search that finds nothing fails like a page whose map drifted.
Before such a run sets `broken`, the runner replays it **once** with the
workflow's fixtures as known-good inputs (a fixture named like a parameter
is that parameter's known-good value), through the same permission gate.
The replay passes (class `ok`) → class `input`, trust stays. It fails →
the original class stands and trust breaks. It is skipped, with the reason
in `failure.replay`, for mutating or destructive workflows, `human` steps,
runs that already used the fixtures, a failing step that used no differing
parameter, and page drift on a run whose steps passed.

**Known gap.** A session the server ended early still looks valid in the
saved state; the run lands on the login page and reads as `drift`.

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
