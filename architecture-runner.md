# Headless Runner

## What It Does

`scripts/run.py` executes a `mode: deterministic` workflow against its mapped
site with **no LLM in the loop**: locators come straight from the page maps,
steps run back-to-back as a blind macro, and the run emits the neutral
`result` object. The demo acceptance flow completes in ~5 seconds.

Four mechanisms make blind execution safe:

- **Permission gate, up front.** The workflow's declared `effect`
  (`read-only | mutating | destructive`) is checked against the environment's
  `allow/ask/deny` policy *before the browser opens*. `ask` prompts a human;
  in CI it degrades to deny. A `verified` workflow gets no special rights —
  trust and permission are independent axes.
- **Personas, not credentials.** Sessions come from a saved browser state
  seeded by a human login (`session`/`human`), or — only where the
  environment's policy allows it — an automated login from runtime secret
  references. No committed file ever holds a credential.
- **Watch.** Every arrival at a fingerprinted page is verified in passing
  (URL pattern + one anchor element). A mismatch or failed step degrades the
  workflow's `trust` to `broken` *in its YAML*; a green run never
  auto-promotes — promotion stays a review decision.
- **Structured failure.** A failed run reports the exact step, the locator as
  tried, resolved variables, the actual URL/title and a screenshot — enough
  for the repair loop (an LLM, on demand) to patch the map without
  re-exploring, then re-verify and restore trust.

```mermaid
flowchart LR
    G["Permission gate<br/>(effect × policy)"] --> S["Session<br/>(persona)"]
    S --> X["Execute steps<br/>+ fingerprint watch"]
    X -->|green| R["result + trust upkeep"]
    X -->|failure| F["failure report"]
    F --> P["Repair (LLM)<br/>patch map, re-run"]
    P --> X
```

## Why It Matters

With a verified map, per-step LLM execution (screenshot → reason → act) is
pure token waste. The runner makes the map the contract: exploration and
repair stay with the LLM, repetition becomes code — fast, deterministic,
CI-runnable (the smoke test runs on every push).

## Bindings

- Runner: `scripts/run.py <workflow> --param k=v [--root <maps>] [--json]`
  (Playwright driving the installed Chrome; the rest of the framework needs
  only PyYAML)
- Policy: `schema/settings.yaml` + `docs/permissions.md`
- Personas: `schema/persona.yaml` · Repair: `.claude/skills/repair/SKILL.md`
- Acceptance example: `sites/sitemapper-demo/workflows/search-issues.yaml`
