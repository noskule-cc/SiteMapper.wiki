# Workflows

## What It Is

A workflow is a named, repeatable step sequence against one or more mapped
sites: navigate, click, input, read, assert, wait, key, or run a site script.
It is a **callable unit**: inputs in, steps run, a neutral `result` object out.

- **`mode: deterministic`** — every step is mechanical and checkable; the
  workflow could run with no LLM in the loop. Tests should be deterministic.
- **`mode: agentic`** — at least one step needs judgement (deciding whether
  two things match, formatting free text), so an LLM must execute it.

Beyond `mode`, two declared axes govern a workflow's life:

- **`effect`** (`read-only | mutating | destructive`) — what it does to the
  site, checked against policy before any run
  ([Permissions](features-permissions)).
- **`trust`** (`draft | verified | broken`) + `verified_at` — whether it has
  been *proven*: broken is set automatically on failure or drift, verified
  only by review ([Watch & repair](features-watch-and-repair)).

Inputs come in two kinds: **parameters** (caller-supplied, prompted at run
time) and **fixtures** (pinned test data, never prompted). Steps reference
both as `$name`, plus `$captured` values from earlier steps — even across
sites in a cross-site workflow. Tenant-portable workflows replace fixtures
with **context roles** and declare a `requires:` contract
([Personas & contexts](concepts-persona-context)).

Hermetic tests add **setup** (force a known state first) and **teardown**
(restore what the test mutated, best-effort even on failure).

A workflow that writes also declares **`rollback`**: `snapshot` means a
**snapshot** phase, run after setup and before the first write, captures the
state about to change, and the run is always recorded so that copy outlives the
session and the machine ([Results](concepts-result)); `none` means nothing to
restore, with a reason (the teardown deletes what the run created; the write is
the point).

Where a workflow lives says what it is. Under a site it is a building block of
that one site. In a project it is a question with its own reason to run, and
there it may declare **`tiers`**: on which tiers of an app it must exist and
pass, may run, and is deliberately absent. One file for every tier, the tier
picked by the `environment` parameter, fixtures keyed by tier
([Apps and projects](concepts-app-project)).

**Script output shape.** A `script` step may carry `shape`, the JSON shape
its output must keep: a type name (`string`, `number`, `bool`, `null` —
`null` meaning *any value*), a mapping of key to shape (`{}` is any
object), or a one-item list. Extra keys and an empty list match; a missing
key, a changed type, a null where an object or list belongs, or output that
is not JSON is **drift**: the run stops at that step with
`scripts.<step>: mismatch` and trust `broken`, and `/repair` points at the
script or its API, never at a locator. Write it with
`python scripts/run.py <workflow> --learn-shape` on a passing run — all or
nothing, comments kept. The *code over LLM* ratchet ends here: explore by
hand, promote to a script, pin the script's output.

Every workflow YAML has a sibling `.md` companion — a human-readable summary
with a Mermaid flowchart of the steps.

## Why It Matters

- The `mode` split is the promotion path of *code over LLM*: work starts
  agentic while the shape is unknown, then the mechanical parts are promoted
  into scripts or deterministic workflows.
- The neutral `result` contract (`schema/result.yaml`) means the caller — an
  agent, a CI job, another system — consumes runs identically, regardless of
  who executed the steps.

## Bindings

- Schema: `schema/workflow.yaml`, `schema/result.yaml`; placement rules:
  `schema/site.yaml`, `schema/project.yaml`, enforced by the `placement`,
  `tiers` and `rollback` checks in `scripts/check.py`
- Executed by `/run` (`.claude/skills/run/SKILL.md`), `/test`
  (`.claude/skills/test/SKILL.md`), and — deterministic workflows — headless via
  [Headless runs](features-headless-runs) / [the runner](architecture-runner)
