# Architecture Overview

## What It Does

SiteMapper separates work on a website into three roles, each given to the
executor that is actually good at it:

1. **Discovery (LLM + human).** An agent explores a site collaboratively with
   the user and writes the findings into YAML site maps — pages, elements,
   locators, and the gotchas only a human can contribute. Happens once per
   site, and again when the site changes.
2. **Execution (code, or an LLM following the map).** A workflow — a named,
   repeatable step sequence — runs against the mapped site. Deterministic
   workflows need no judgement at all; every step is mechanical and checkable.
3. **Repair (LLM, on demand).** When execution fails because the site drifted,
   an agent inspects the live page, patches the map, re-verifies — and
   execution is fast again.

The flow between the roles:

```mermaid
flowchart LR
    D["Discovery<br/>(LLM + human)"] -->|writes| M["Site map<br/>(YAML)"]
    M -->|drives| E["Execution<br/>(workflow run)"]
    E -->|emits| R["result"]
    E -->|on failure| P["Repair<br/>(LLM)"]
    P -->|patches| M
```

## Why It Matters

- **Speed and cost.** Per-step LLM execution (screenshot → reason → act) is
  the bottleneck and pure token waste once the map is known. A verified map
  makes runs mechanical.
- **Resilience.** Failures don't dead-end: the structured failure feeds the
  repair loop, and the map self-heals instead of rotting.
- **Host independence.** Maps, workflows and results are neutral YAML
  contracts. Any agent harness — or a plain program — can execute against
  them; nothing in the contract names a specific tool.

## Governing principles

| Principle | One line | Reference |
|---|---|---|
| Information minimalism | document only what can't be derived | `docs/INFORMATION_MINIMALISM.md` |
| Knowledge placement | every fact has exactly one home | `docs/knowledge-placement.md` |
| Code over LLM | whatever can run as code, runs as code | `docs/code-over-llm.md` |

The first is the [aiDocs](https://github.com/noskule/aiDocs) standard, adopted
whole — the repo carries a version stamp and updates from upstream with
`/update-aidocs`. The other two are SiteMapper's own; the standard has no
equivalent for either.

## Current state

All three roles are implemented: discovery and LLM-driven execution as skills
(`/map-site`, `/run`, `/test`, `/verify-map`), headless execution via
`scripts/run.py` (see [the runner](architecture-runner)), and repair as the
`/repair` skill consuming the runner's structured failure report.
