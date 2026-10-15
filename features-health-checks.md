# Health Checks

## What It Does

Repo health is code, not vigilance. `python scripts/check.py` is the single
entry point — fifteen checks, non-zero exit on failure:

`yaml` (everything parses) · `schema` (keys in files vs. the templates) ·
`listings` (site/project/app listings vs. disk; a project has a kind) ·
`companions` (every workflow has its `.md`) · `apps` (a tier is a real site
whose environment agrees with it) · `placement` (a site workflow carries
nothing that makes it a project workflow) · `tiers` (a tiered workflow's tiers
are the app's, complete, and match its environment parameter) · `scripts`
(every script has one home that covers every caller) · `parity` (the tiers'
page maps match, or the difference is declared with a reason) · `rollback`
(a workflow that writes says how its change could be undone) · `produced`
(nothing a run wrote is in the tree) · `links` (markdown links and path refs
resolve, case-sensitively) · `bindings` (every skill and agent is registered
and carries real instructions; every project doc is reachable from a
navigation file) · `inventory` / `overview` (generated views not stale).

Around it:

- `python docs/tools/check-docs.py` is the second mechanical gate, covering the
  aiDocs doc set: orphan pages, index consistency, template hygiene, and the
  entry points named in `feature-map.md` still resolving in the source tree.
- `python scripts/inventory.py` regenerates the two views (`inventory.md`,
  `overview.html`); its `--check` fails when either is stale.
- **CI runs it all on every push** — both check scripts plus the headless
  runner smoke test — so a PR that unlists a page or leaves a view stale fails
  with the file named. Linux CI is also the honest judge of path casing.
- `/maintain change` dispatches whichever of these the branch diff triggers;
  `/maintain full` adds the judgment battery at epic close. The registry both
  read from is `docs/tools/jobs.md` — never a hardcoded list.
- `--root <maps>` points every tool at a map repository, `--projects` at a
  projects tree that sits beside it: same guarantees, zero copied code (map
  repos get the same guard via a workflow template).
- The one health question that genuinely needs an LLM — *can a fresh agent
  navigate the docs?* — is the `validation-llm` sub-agent, run after
  restructurings.

## Why It Matters

Of nine documentation-drift findings in the last full manual audit, seven
were mechanically detectable — a script would have caught each the day it
appeared, instead of an expensive LLM read months later. The checks were
also mutation-tested: re-introduced findings are flagged by name.

## Bindings

- `scripts/check.py`, `docs/tools/check-docs.py`, `scripts/inventory.py`,
  `.github/workflows/check.yml`
- Job registry, trigger classes and how to read a failure: `docs/tools/jobs.md`
  (dispatched by `/maintain`); principle: `docs/code-over-llm.md`
