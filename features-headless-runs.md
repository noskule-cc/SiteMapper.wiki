# Headless Runs

## What It Does

`python scripts/run.py <workflow> --param k=v [--record] [--root <maps>]`
executes a `mode: deterministic` workflow with **no LLM in the loop**,
driving your installed Chrome (Playwright, `channel="chrome"` — no browser
download; the rest of the framework needs only PyYAML).

- **Locators come straight from the map** — the page-map strategies
  (`text`, `aria-label`, `role`, `data-testid`, `css`) dispatch 1:1 to
  browser locators.
- **Deep-link first**: a page with a placeholder-free `url_pattern` is
  navigated directly, never click-chained.
- **Blind-macro execution**: steps run back-to-back on auto-waiting; checks
  happen only at `assert` steps, fingerprint arrivals, and `wait_for` hints.
- Variables resolve params → context roles/ids → fixtures → captures
  ([Personas & contexts](concepts-persona-context)); `setup` failure means
  `error`, `teardown` runs best-effort even after failures.
- It **refuses** what it cannot honestly run: agentic workflows, `verify`
  steps, an undeclared `effect`, a denied permission class — all before the
  browser opens.

## Why It Matters

With a verified map, per-step LLM execution (screenshot → reason → act) is
the bottleneck and pure token waste. Headless runs make repetition free:
the acceptance workflow completes in ~5 seconds and runs in CI on every
push as the smoke test.

## Bindings

- `scripts/run.py`; consent flags `--yes-write` / `--yes-destructive` /
  `--yes-auth` ([Permissions](features-permissions)); `--headed` to watch it
- Output: the [result object](concepts-result) (`--json`), a `results/`
  record (`--record`)
- From the browser: the dashboard's ▶ run button
  ([Dashboard](features-dashboard)); design detail:
  [the runner](architecture-runner)
