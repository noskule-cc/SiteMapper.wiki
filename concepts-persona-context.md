# Personas & Contexts

## What It Is

The three-layer split behind every run: **who is logged in** (persona),
**which tenant with which data** (context), **what happens** (workflow).
Workflows stay pure behavior — they reference *roles*, never entities.

**Persona** (`sites/<site>/personas/<name>.yaml`) — an identity and an auth
*method*, never a credential value:

| `auth:` | Runner behavior |
|---|---|
| `session` | load saved browser state; **fail loud** when expired — never re-login silently |
| `human` | headed browser, a person logs in once, state saved for later runs |
| `automated` | fill the login form from `env:` secret references — only where the environment's `auth` permission allows |

Browser state lives in gitignored `.runner/state/` — it is a credential and
never enters version control.

**Context** (`sites/<site>/contexts/<name>.yaml`) — tenant identifiers
(`ids:`), data roles (`roles:` — "which entity plays this part for THIS
tenant"), and traits (`flags:`). A workflow declares what it needs
(`requires:`); a bad pairing **fails before the run starts**, listing what
is missing.

## Why It Matters

- Adding a tenant = writing one context file. No workflow edits, no forks.
- Credentials structurally cannot land in the repo — personas hold methods
  and references, secrets stay in the environment or the saved session.
- The historical failure this prevents: hand-adapted tenant data mid-run and
  ad-hoc tenant juggling in teardown (the 2026-07-03 incident class).

## Bindings

- Schemas: `schema/persona.yaml`, `schema/context.yaml`; the `requires:`
  contract in `schema/workflow.yaml`
- Runner: `--persona <name>` / `--context <name>` (each defaults to the
  site's only one); `$name` resolves params → context roles/ids → fixtures
  → captures
- Permission gate for automated login: [Permissions](features-permissions)
