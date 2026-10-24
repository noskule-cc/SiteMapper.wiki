# Watch & Repair

## What It Does

Drift is discovered **as a side effect of normal work**, and fixing it is a
consent-gated loop:

1. **Watch.** Every arrival at a fingerprinted page — deep link or click
   chain — verifies the fingerprint (URL pattern + one anchor element) in
   passing. A script step's stored `shape` does the same for an API's
   output. A mismatch, or a failure of class `drift` or `assert`,
   downgrades the workflow's `trust:` to `broken` **in its YAML**, naming
   the drifted pages, and produces the structured failure report
   ([Results](concepts-result)). Failures the map did not cause (`auth`,
   `input`, `refused`, `error`) leave trust alone.
2. **Repair.** `/repair <workflow>` branches on the failure `class`: it
   patches the map only for `drift`, and for every other class follows
   `next` once and reports. For page drift it consumes the report: look at the
   screenshot and the live page first, re-find the element by alternative
   strategies, **patch the map only** (never a workflow step, never a
   weakened assert), check the page's neighbours while there, re-run,
   restore trust. Can't find it → ask for a focused re-map; a guessed
   locator is worse than a missing one.
3. **No auto-promotion.** A green run of a `draft` workflow promotes
   nothing — `verified` is a review decision, recorded in `verified_at` and
   refreshed by later green runs. (A test can pass for the wrong reason.)

On-demand sweeps use the same vocabulary: `/verify-map <site>`
interactively, or the read-only `verify-map` sub-agent as a background
sweep — so repair has one input format regardless of who found the drift.

## Why It Matters

Maps rot silently; the classic failure is discovering it months later
during a live run. Watch moves discovery to the day it happens, and the
consent gate on repairs prevents the auto-repair failure mode: a
plausible-but-wrong locator that fails only sometimes.

## Bindings

- Watch: built into `scripts/run.py`; fingerprints in `schema/page.yaml`
- Repair: `.claude/skills/repair/SKILL.md`; sweeps: `.claude/skills/verify-map/SKILL.md` +
  the `verify-map` sub-agent
- Trust lifecycle: `schema/workflow.yaml` (`trust`, `verified_at`)
