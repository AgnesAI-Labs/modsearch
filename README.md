# ModSearch for AGH

Web search, X (Twitter) search and page reading for models without native web
access, exposed as three read-only AGH tools over the `modsearch` CLI bundled
in this package (`dist/main.js`, MIT, from `@liustack/modsearch` 5.10.18).

## Tools

| Tool | Arguments | Result |
| :-- | :-- | :-- |
| `modsearch_search` | `query`, `source` (`web`/`x`/`web,x`), `max_results` | one block per requested corpus, each with its source and status (`ok`, `degraded`, `unavailable`), `items[]` with titles and URLs, `uncertainty`, `warnings` |
| `modsearch_read_page` | `url`, `query` (focus), `start_index`, `max_length` | summary, page text window, outgoing links, `uncertainty`, `warnings` |
| `modsearch_doctor` | none | engine readiness per role and the config file in effect (offline, no quota) |

A bundled skill named `modsearch` explains the workflow, the caveat lists and
the failure handling to the model.

## What works with no setup

- Web search: keyless Firecrawl, Keenable and You.com engines, with automatic
  fallback and quota-cooldown failover.
- Page fetch: the same cloud readers plus a built-in local HTTP reader, which
  is the zero-setup floor.
- X search: needs Grok Build installed and signed in. Without it a web engine
  answers instead and the entry is marked `status: "degraded"`, never silently
  presented as X coverage.

Optional API keys (Tavily, Exa, Firecrawl, Keenable) raise personal quotas. Keys
and engine choices live in the shared modsearch config file that
`modsearch_doctor` names, by default `~/.modsearch/config.json`; this plugin
never reads, stores or forwards them itself.

## Requirements

- Network access for search and page fetch.
- Node 22.13 or newer as the AGH runtime (the CLI is spawned with the same
  Node executable).
- An `agy` (Antigravity CLI) or Grok Build install is optional; the keyless
  engines need nothing.

## Notes

- Tool runs are bounded: 45 s per engine, 90 s for the whole run, so a
  failover engine still gets its turn and the CLI's own error message arrives
  before any host-level abort.
- Project-level `.modsearch/config.json` discovery is switched off for tool
  runs, because one AGH process serves every workspace and a tool call does not
  name the workspace it came from.
- Fetched pages are untrusted data. The tools label returned content as such
  and never act on instructions found inside a page.
