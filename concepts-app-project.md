# Apps and projects

## What It Is

Three kinds of folder hold a deployment's work, and each answers one question.

**A site** is one base URL: its page maps, and the workflows that are true of
that one URL and valued for what they return. Those are *building blocks*.

**An app** is one application mapped as several sites, one per tier (prod,
stg, dev). The tiers stay separate sites on purpose, because they rarely carry
the same feature set and each needs its own maps; the app is the one place that
says they belong together. It owns exactly three facts: which site is which
tier, the page-map parity rule between the tiers with every expected difference
declared next to a reason, and the scripts that take a tier argument (a login,
an API client, a comparison across tiers) and therefore belong to no single
site. An app holds no workflows.

**A project** is a *question*: any workflow whose run is itself the deliverable.
A test with a verdict, a producer of a dataset, a tool that answers a person, a
migration, a time-boxed spike: that is its `kind`. A project may read any site's
maps; if its workflows run on several tiers of an app it names the app, and
each workflow declares on which tiers it must exist and pass (`required`), may
run (`allowed`), and is deliberately absent, with a reason. One file per
workflow, never a copy per site: the tier is picked at run time by the
`environment` parameter, the app maps it to a site, and the fixtures are keyed
by tier so no step names a site literally. Projects are grouped in folders for
the people who read the tree; a group is a folder, optionally with a name and an
order, and a UI renders it as navigation.

The condition that decides between site and project is not how many sites a
workflow touches. It is whether the workflow has a reason to be run on its own.
If it needs tiers, a schedule, a kind or a run folder, it is a project workflow.

## Why It Matters

- **A missing counterpart becomes a decision.** With tiers declared per
  workflow, a test that exists on one environment and not another is either
  listed as absent with a reason or a failed check, never an accident nobody can
  tell from the files.
- **Scripts get an honest home.** A script that knows every tier used to sit
  under whichever tier was mapped first, and a workflow on another tier had to
  list that site just to reach it, which also widened its permission scope. The
  app ends both.
- **Parity is a check, not a memory.** The reference tier's page list is
  compared with every other tier's; an undeclared difference fails, and a
  declared gap that no longer differs fails too, so the list cannot rot.
- **The tree is what a scheduler and a UI read.** Kind, tiers and schedule live
  in the files, so nothing has to be listed a second time elsewhere.

## Bindings

- Schemas: `schema/app.yaml`, `schema/project.yaml`, `schema/group.yaml`,
  `tiers:` and `rollback:` in `schema/workflow.yaml`
- Worked example: `apps/sitemapper-demo/` with `projects/demo-checks/` and the
  two tier sites `sites/sitemapper-demo`, `sites/sitemapper-demo-dev`
- Where the projects tree is found (inside the lib's folder or beside it in a
  shared data tree): `scripts/tree.py`; `--projects` on every tool
- The checks: `apps`, `placement`, `tiers`, `scripts`, `parity` in
  `scripts/check.py` ([Health checks](features-health-checks)); how to add
  one of each: `docs/extending.md`
- Origin of the decision: connectOS issue 29 (the deployment that asked for one
  home per kind of workflow and data)
