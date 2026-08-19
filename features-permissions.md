# Permissions

## What It Does

Every executor — LLM session, headless runner, dashboard server — enforces
one machine-readable policy: **action classes × allow/ask/deny, checked
before anything runs.**

| Class | Covers | Default |
|---|---|---|
| `read` | navigate, read, assert | allow |
| `write` | creating/editing data, form submission | ask |
| `auth` | logging in without a human | ask |
| `destructive` | deleting what the run did not create | deny |

A workflow **declares** what it does (`effect: read-only | mutating |
destructive`) — declared, not inferred, because a runner cannot judge
whether a click mutates. Policy lives in the layered settings
(`config.yaml` → `site.yaml` → page), keyed by environment: dev may allow
what production asks about.

The `ask` channel is per host: an agent asks in the conversation; the CLI
prompts on the TTY or takes an explicit `--yes-<class>`; **in the live
dashboard the button is the ask channel** — the server returns the question,
the confirmation click consents for that one run; **non-interactive (CI,
schedulers), `ask` degrades to `deny`.** And `trust: verified` grants
nothing — proven-to-run never means allowed-to-write.

## Why It Matters

This is the structural fix for the incident class where a blind teardown
deleted data it didn't own (2026-07-03): a destructive step can no longer
run unattended in an environment whose policy says ask or deny. And it turns
"never automate logins" into an honest per-environment decision instead of a
blanket rule.

## Bindings

- The model: `docs/PERMISSIONS.md`; schema: `schema/settings.yaml`
  (`policy.permissions`; `safe_to_submit_forms` survives as a legacy alias)
- Enforced in `scripts/run.py` (up-front gate, strictest site wins) and
  `scripts/serve.py` (server-side — the browser is untrusted UI)
