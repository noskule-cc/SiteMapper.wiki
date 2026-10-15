# Framework vs. Deployment

## What It Is

SiteMapper is split into two kinds of repository:

| | Framework (this repo, public) | Map repository (per deployment, private) |
|---|---|---|
| Holds | schemas, scripts, skills, docs, one demo app with two tier sites and one project | real site maps, apps, projects, guardrails |
| Example content | `sites/sitemapper-demo/`, `apps/sitemapper-demo/`, `projects/demo-checks/` | fleet data, tenant names |
| Guardrails | `docs/guardrails-template.md` (how to write them) | `docs/guardrails.md` (the rules themselves) |
| Bootstrap | — | copy the `data/` skeleton from the framework |

What a run writes belongs to neither: a recorded run goes to the **runs
store**, what runs learn to the state store, a contracted dataset to the
datasets store. All three sit outside git ([Results](concepts-result)).

A deployment may keep every tool's data in **one tree**: the lib's own folder
(sites, apps, config) beside a lib-neutral `projects/` tree and the stores.
The framework's tools find that layout as well as the classic one where
projects sit inside the map repository, and `--root`, `--projects`, `--runs`
name the three roots explicitly, so a map repository gets the same mechanical
guarantees without carrying its own copies of anything.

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
