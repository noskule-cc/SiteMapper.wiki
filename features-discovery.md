# Discovery

## What It Does

`/map-site <site>` is a **collaborative walk**: the agent reads each page,
proposes elements with semantic locators, and the human confirms, corrects,
and contributes what no DOM contains — the gotchas. Corrections are
persisted the moment they are given: a corrected click target becomes a
page gotcha phrased as the rule, a volunteered direct URL becomes the
page's `url_pattern`, a "skip those" becomes a site note. A correction that
has to be repeated next session was lost.

**Endpoints.** When the host can read network requests, `/map-site` also
lists the API calls a page made, drops assets, analytics and beacons, and
proposes the rest as the page's `endpoints`: method, a URL with a
`{placeholder}` for every record id and query value, the elements whose
values appear in the request, and the response's top-level keys. You
confirm, rename or reject each one and **declare its effect** — never
inferred from the method. A rejected endpoint becomes a gotcha so the next
session does not propose it again; each confirmed read endpoint is
suggested as an `action: script` step. A host without the capability skips
this with a note. On the demo issues list (2026-10-24, headless Chrome) the
page loaded 7 JSON fetches next to 275 scripts, 43 stylesheets and 6
beacons; the list's own data comes from `/issues?q=&page=`, the HTML
page's path answering JSON to a fetch.

For the mechanical first pass there is the **`map-site-scout`** sub-agent:
read-only reconnaissance of one page that returns a *draft* page map plus
its open questions — the agenda for the human half. It never writes to
`sites/`; drafts become maps only through review.

Discovery is deliberately the one part of SiteMapper that is **never
mechanized**. That boundary is load-bearing: script it, and you get maps
generated from the DOM with no human correction and no gotchas — losing
exactly the surface that makes the maps worth having.

## Why It Matters

Everything downstream — headless speed, blind macros, trustworthy tests —
rests on the map being *true*, and truth about a UI includes behavior only
a human has observed ("Escape collapses the pane", "the grid is
virtualized"). One good discovery session pays for every run after it.

## Bindings

- Skill: `.claude/skills/map-site/SKILL.md` (incl. the Persist Corrections rules);
  sub-agent: `.claude/agents/map-site-scout.md`
- The boundary: `docs/code-over-llm.md`; output shape:
  [Site maps](concepts-site-map), `schema/page.yaml`
