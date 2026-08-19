# Health Checks

## What It Does

Repo health is code, not vigilance. `python scripts/check.py` is the single
entry point — eight checks, non-zero exit on failure:

`yaml` (everything parses) · `schema` (keys in files vs. the templates) ·
`listings` (site/project listings vs. disk) · `companions` (every workflow
has its `.md`) · `links` (markdown links and path refs resolve,
case-sensitively) · `bindings` (every skill/sub-agent doc has a binding and
is registered) · `inventory` / `overview` (generated views not stale).

Around it:

- `python scripts/inventory.py` regenerates the two views (`inventory.md`,
  `overview.html`); its `--check` fails when either is stale.
- **CI runs it all on every push** — the checks plus the headless runner
  smoke test — so a PR that unlists a page or leaves a view stale fails
  with the file named. Linux CI is also the honest judge of path casing.
- `--root <maps>` points every tool at a map repository: same guarantees,
  zero copied code (map repos get the same guard via a workflow template).
- The one health question that genuinely needs an LLM — *can a fresh agent
  navigate the docs?* — is the `validation-llm` sub-agent, run after
  restructurings.

## Why It Matters

Of nine documentation-drift findings in the last full manual audit, seven
were mechanically detectable — a script would have caught each the day it
appeared, instead of an expensive LLM read months later. The checks were
also mutation-tested: re-introduced findings are flagged by name.

## Bindings

- `scripts/check.py`, `scripts/inventory.py`, `.github/workflows/check.yml`
- Routine + how to read failures: `docs/MAINTENANCE.md`; job registry:
  `docs/JOBS.md`; principle: `docs/CODE_OVER_LLM.md`
