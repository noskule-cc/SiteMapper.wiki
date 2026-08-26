# Framework vs. Deployment

## What It Is

SiteMapper is split into two kinds of repository:

| | Framework (this repo, public) | Map repository (per deployment, private) |
|---|---|---|
| Holds | schemas, scripts, skills, docs, one demo site | real site maps, workflows, projects, results, guardrails |
| Example content | `sites/sitemapper-demo/` | fleet data, tenant names, run records |
| Guardrails | `docs/guardrails-template.md` (how to write them) | `docs/guardrails.md` (the rules themselves) |
| Bootstrap | — | copy the `data/` skeleton from the framework |

The framework's `scripts/check.py` and `scripts/inventory.py` accept
`--root <path>` so a map repository gets the same mechanical guarantees
without carrying its own copies.

## Why It Matters

Site maps of real applications accumulate exactly the data that must never be
public: customer names, device identifiers, hostnames, run results. Splitting
the repos makes the safe/unsafe boundary a **repository boundary** instead of
a per-file judgement call — the framework can be shared, and nothing in a
deployment leaks by default.

## Bindings

- Skeleton: [`data/`](https://github.com/noskule-cc/SiteMapper/tree/main/data)
  in the framework repo
- Naming convention in `docs/`: UPPERCASE files are the fixed aiDocs standard,
  updated from upstream and never edited here; lowercase files are this
  project's own — see [`docs/INDEX.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/INDEX.md)
  and [`docs/project-index.md`](https://github.com/noskule-cc/SiteMapper/blob/main/docs/project-index.md)
