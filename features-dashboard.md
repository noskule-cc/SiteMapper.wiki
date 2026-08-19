# Dashboard

## What It Does

`docs/overview.html` is the single pane of glass over a mapped estate: every
site, every process (workflow or script), every project, searchable and
filterable, with a landscape graph of what spans what. It is **generated** —
`python scripts/inventory.py` renders it from the same collectors as
`inventory.md`, and `check.py` fails when it is stale.

Every workflow card carries the facts a reader needs before acting:

- **mode** (deterministic/agentic), **trust** (draft / verified with date /
  broken), **effect** (read-only / mutating / destructive)
- the **last run**, linked to its `results/` record
- the exact **invocation** — the headless runner command for deterministic
  workflows, `/run` for agentic ones

**One page, two modes.** Opened as a file (or published as a read-only
Artifact), the buttons copy the command to the clipboard — a human runs it.
Served locally —

```bash
python scripts/serve.py [--root ../<your-maps>]
```

— the same page goes **live** at `http://127.0.0.1:8765/`: rendered fresh on
every load (never stale), and the run buttons of deterministic workflows
execute for real via the headless runner, with the result rendered inline on
the card.

## Why It Matters

- A deployment's estate outgrows anyone's head fast (ten sites, dozens of
  processes); the dashboard is the answer to "what do we have and what can I
  run?"
- Trust and effect on the card mean the decision "is it safe to click this?"
  needs no digging.
- The live mode closes the loop — see it, run it, see the result — without
  giving up safety: **the button is the ask channel.** The permission gate
  stays server-side; a `read-only` run just runs, a `mutating` one shows the
  same question the terminal would ask and consent applies to that single
  run, and `deny` cannot be overridden from the page at all.

## Which copy am I looking at?

Every render says so itself, as a badge in the header:

| Badge | Meaning |
|---|---|
| **local copy — this machine only** | the committed `docs/overview.html`, opened as a file |
| **live — localhost only, not published** | served by `scripts/serve.py`; run buttons are real |
| **shareable copy — published snapshot, built \<date\>** | the standing Artifact — the only variant reachable by URL |

## Standing Artifact & deploy

The **framework** page is additionally published as a standing Claude
Artifact — a shareable rendered snapshot for people without a clone:
<https://claude.ai/code/artifact/88589587-c88d-4092-b4d7-3e1ac07e47a7>.

**Deploy is automatic.** The `deploy-dashboard` cloud routine republishes
the standing artifact on every push to `noskule-cc/SiteMapper` (GitHub
webhook) and daily at 03:00 UTC as a safety net. It rebuilds the page in the
cloud and runs the guardrail check itself — title must be the framework
page, links absolute — before publishing. So: **push → the shared page
updates itself.**

The live page's top-right actions reflect this: **share link** copies the
standing URL and renders gray/dashed exactly when your local state is not
shared yet (uncommitted changes, or HEAD not pushed); **deploy** builds the
shareable copy for the rare out-of-band case, publishing via the
`/deploy-dashboard` skill (artifact publishing needs an agent session).

The guardrail is structural, not behavioral: the deploy endpoint **refuses a
map repository**, the buttons only render on the framework tree, and the
routine independently verifies the page title before publishing. Deployment
dashboards are never published — served locally, they are already where they
belong.

## Bindings

- Generator: `scripts/inventory.py` + `scripts/overview.py` (`--root` for a
  map repository — the page is titled after the tree it renders)
- Live server: `scripts/serve.py` — localhost only, stdlib only; API:
  `GET /api/inventory`, `GET /api/results`, `POST /api/run/<workflow>`
- Permissions: `docs/PERMISSIONS.md` ("the button is the ask channel");
  execution: [the headless runner](architecture-runner)
- Agentic workflows never get a run button — they need an LLM host and keep
  their `/run` copy affordance
