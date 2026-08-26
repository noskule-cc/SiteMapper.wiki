# SiteMapper

SiteMapper turns human-guided exploration of a web application into **verified,
machine-readable site maps** — and then uses those maps to run repeatable
workflows fast, with as little LLM involvement as possible.

The governing idea: **LLM for decisions, code for work.** An agent and a human
map a site together once; after that, navigation and testing are mechanical.

## Where things are documented

| You want to know... | Look in... |
|---|---|
| How do I do X? | **[The Manual](manual)** — every task, one row each |
| How SiteMapper functions (this wiki) | [Architecture](architecture-overview) · [Site maps](concepts-site-map) · [Workflows](concepts-workflow) |
| How to operate it (skills, schemas, principles) | the repo's docs — humans start at [`docs/README.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/README.md), AI agents at [`docs/AGENTS.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/AGENTS.md) |
| Which skill or agent does what | [`docs/skills-and-agents.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/skills-and-agents.md) |
| What exists in a repo right now | `docs/inventory.md` / `docs/overview.html` (generated) |
| Open decisions and planned work | [GitHub Issues](https://github.com/noskule-cc/SiteMapper/issues) |

## Scope of this wiki

This wiki documents the **framework** — behavior, architecture, domain
concepts. It is public. Deployment-specific documentation (real sites, real
data, standing guardrail rules) lives in each deployment's own private map
repository — see [Framework vs. deployment](concepts-framework-vs-deployment).
