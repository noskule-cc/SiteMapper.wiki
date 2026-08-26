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

- Schema: `schema/workflow.yaml`, `schema/result.yaml`
- Executed by `/run` (`.claude/skills/run/SKILL.md`), `/test`
  (`.claude/skills/test/SKILL.md`), and — deterministic workflows — headless via
  [Headless runs](features-headless-runs) / [the runner](architecture-runner)
