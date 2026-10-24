# Site Maps

## What It Is

A site map is a set of YAML files describing one web application: a `site.yaml`
(base URL, settings, scripts) and one file per **page template** — not per
record. Each page file names its purpose, its elements (semantic name +
locator), and its **gotchas**.

Key properties:

- **Pages are templates.** A URL with a record id is written with a
  `{placeholder}`; one file covers every instance of that page type.
- **Elements are semantic.** A workflow says `click element: save-button`;
  the map owns *how* to find it (text, aria-label, role, data-testid, or css).
  When the site changes, the map is patched — workflows stay untouched.
- **Gotchas are the primary documentation surface.** Non-obvious behavior a
  human discovered ("Escape collapses the pane", "the grid is virtualized")
  cannot be derived from the DOM. This is why discovery is never fully
  mechanized.
- **Capability-dependent elements** are mapped once and flagged, not assumed
  present — the same page template can render differently per record.
- **A fingerprint** (URL pattern + one anchor element, referenced by name)
  gives every arrival a cheap truth check — the input to
  [Watch & repair](features-watch-and-repair).
- **Endpoints** are the API requests behind a page, stored as *shapes*,
  never as captured requests: no header, cookie, token or literal query
  value, and no free text — the entry's snake_case `name` and the page's
  `purpose` carry the meaning. `python scripts/check.py` fails a page that
  holds a credential-shaped value and never prints it. An endpoint is where
  a site script starts: the script takes the shape from the map and its
  credentials from a persona's `env:` or `keyring:` reference.

## Why It Matters

The map is the contract that makes everything else cheap: execution doesn't
reason, verification is a diff against reality (`/verify-map`), and repair is
a targeted patch instead of a re-exploration.

## Bindings

- Schema: `schema/page.yaml`, `schema/site.yaml` (commented templates — the
  schema documents itself)
- Created by the `/map-site` discovery session (`.claude/skills/map-site/SKILL.md`)
- Checked for drift by `/verify-map` (`.claude/skills/verify-map/SKILL.md`)
