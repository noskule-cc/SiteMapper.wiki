# Manual

The operator's index: every task the system supports, and the one place to
start it from. One row per task — the linked page or doc carries the how.
(Commands are the Claude Code bindings; on other hosts, read the named file
in `.claude/skills/` — it carries the complete instructions in capability
terms — and follow it directly. Registry:
[`docs/skills-and-agents.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/skills-and-agents.md).)

## Mapping & keeping maps true

| I want to… | Do this | Detail |
|---|---|---|
| Map a new site (with a human in the loop) | `/map-site <site>` | [Site maps](concepts-site-map) |
| Get a first-draft page map to review | invoke the `map-site-scout` sub-agent | drafts only, never writes |
| Check a whole site for drift | `/verify-map <site>`, or the `verify-map` sub-agent for a background sweep | [Site maps](concepts-site-map) |
| Fix the map after a failed headless run | `/repair <workflow>` with the runner's `--json` report | [Headless runner](architecture-runner) |

## Running work

| I want to… | Do this | Detail |
|---|---|---|
| See what workflows exist | `/list-workflows [site]`, or the [Dashboard](features-dashboard) | [`docs/inventory.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/inventory.md) (generated) |
| Run any workflow in an agent session | `/run <workflow>` | [Workflows](concepts-workflow) |
| Run a deterministic test, get a result record | `/test <workflow>` | [Workflows](concepts-workflow) |
| Run headless — no LLM at all | `python scripts/run.py <workflow> --param k=v [--record] [--root <maps>] [--projects <dir>]` | [Headless runner](architecture-runner) |
| Run a tiered workflow on one tier | add `--param environment=<tier>`; the app maps the tier to its site | [Apps and projects](concepts-app-project) |
| Declare that a test must pass on every tier, or why it is absent on one | `tiers:` on the project workflow (`required` / `allowed` / `absent: {tier: reason}`) | [Apps and projects](concepts-app-project) |
| Bind the tiers of one application together | `apps/<app>/app.yaml` (tier map, page-map parity with declared gaps, tier scripts) | [Apps and projects](concepts-app-project) |
| Keep the pre-state of a mutating run | `rollback: snapshot` plus a `snapshot:` phase; the run folder holds it | [Results](concepts-result) |
| Run as a specific login / tenant | add `--persona <name>` / `--context <name>` | [`schema/persona.yaml`](https://github.com/noskule-cc/SiteMapper/blob/main/schema/persona.yaml), [`schema/context.yaml`](https://github.com/noskule-cc/SiteMapper/blob/main/schema/context.yaml) |
| Pre-authorize an ask-class run | `--yes-write` / `--yes-destructive` / `--yes-auth` | [Runner § permissions](architecture-runner) |

## Seeing the estate

| I want to… | Do this | Detail |
|---|---|---|
| Browse everything (sites, processes, projects) | open `docs/overview.html`, or serve it live: `python scripts/serve.py [--root <maps>]` → `http://127.0.0.1:8765/` | [Dashboard](features-dashboard) |
| Know which copy I'm looking at | read the badge next to the title (local / live / shareable) | [Dashboard](features-dashboard) |
| Run a workflow from the page | live mode's ▶ run button (permission-gated server-side) | [Dashboard](features-dashboard) |
| Share the framework dashboard | the **share link** button — gray means "your changes aren't shared yet"; deploy is automatic on push | [Dashboard](features-dashboard) |
| Get the machine-readable inventory | `GET /api/inventory` on the live server (sites, apps, projects, workflows) | [Dashboard](features-dashboard) |
| Deploy the shared page out of band | `/deploy-dashboard` (normal path is automatic on push) | [Dashboard](features-dashboard) |

## Keeping the repo healthy

| I want to… | Do this | Detail |
|---|---|---|
| Check everything before a commit | `python scripts/check.py [--root <maps>]` and `python docs/tools/check-docs.py` | [`docs/tools/jobs.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/tools/jobs.md) |
| Run only the checks my branch actually needs | `/maintain change` | [`docs/tools/jobs.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/tools/jobs.md) |
| Run the full battery at the end of an epic | `/maintain full` | [`docs/tools/jobs.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/tools/jobs.md) (Cycle-End Binding) |
| Regenerate the inventory + dashboard | `python scripts/inventory.py [--root <maps>]` | [`docs/tools/jobs.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/tools/jobs.md) |
| Know what runs in CI | both check scripts + the runner smoke test, every push | [`.github/workflows/check.yml`](https://github.com/noskule-cc/SiteMapper/blob/main/.github/workflows/check.yml) |
| Audit the docs for stale content | invoke the `validation-docs` agent, or `/validate-docs` | [`.claude/agents/validation-docs.md`](https://github.com/noskule-cc/SiteMapper/blob/main/.claude/agents/validation-docs.md) |
| Pull the latest aiDocs standard | `/update-aidocs` | [`docs/.aidocs-version`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/.aidocs-version) records the adopted commit |
| Test the docs on a fresh LLM | invoke the `validation-llm` sub-agent | [`.claude/agents/validation-llm.md`](https://github.com/noskule-cc/SiteMapper/blob/main/.claude/agents/validation-llm.md) |
| Write a workflow's companion `.md` | invoke the `workflow-companion` sub-agent | [`.claude/agents/workflow-companion.md`](https://github.com/noskule-cc/SiteMapper/blob/main/.claude/agents/workflow-companion.md) |
| Add a skill / agent / action / schema key | follow the pattern | [`docs/extending.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/extending.md) |

## Structure & rules (the five-minute orientation)

- [Architecture overview](architecture-overview) — the three roles: discovery (LLM+human), execution (code), repair (LLM on demand)
- [Framework vs. deployment](concepts-framework-vs-deployment) — public tooling, private maps; never mix
- Permissions — what a run may do: [`docs/permissions.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/permissions.md) (action classes × allow/ask/deny; `trust` never grants permission)
- Where facts live — [`docs/knowledge-placement.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/knowledge-placement.md); whether to write them down at all — [`docs/INFORMATION_MINIMALISM.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/INFORMATION_MINIMALISM.md)
- Triaging a bug — [`docs/feature-map.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/feature-map.md) maps a symptom to the code entry point where reading starts

*Not yet shipped, tracked in issues: scheduled recurring runs (#4/#32 — the NUC), NUC hosting of the dashboards (#32).*
