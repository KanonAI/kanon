# Run directory format

Everything lives under `.kanon/runs/<UTC-stamp>/` (e.g.
`runs/2026-07-16T14-05-00Z/`). The disk is the crawl's source of truth — the
assemble tool reads these files mechanically, and *you* re-read them to
recover state and to synthesize.

```
manifest.json          # the crawl state machine — update after EVERY screen
screens/NNN-<slug>.json# one file per visited screen, written immediately
transitions.jsonl      # append-only: one {fromUrl, action, toUrl} per line
signals-digest.md      # written by discover-collect — the evidence base
signals.json           # written by discover-collect — stats, expectations, routes
signals-raw.json       # written by discover-collect — the raw harvest, for assemble (never read it)
draft-proposal.json    # written by discover-collect — the draft you PATCH
draft-report.md        # written by discover-collect — usable verdict + gaps
patch.json             # your edit script (collector mode — you write this)
patch-report.md        # written by apply-patch — remaining IA-law violations
proposal.json          # apply-patch output (or yours, in fallback modes)
report.md              # human-readable summary table (you write this too)
bundle.json            # written by kanon_assemble_bundle — never by hand
```

## manifest.json

```json
{
  "targetUrl": "https://app.example.com",
  "repoSlug": "acme/app",
  "role": "admin",
  "startedAt": "2026-07-16T14:05:00Z",
  "model": "<your model id>",
  "status": "crawling | synthesizing | assembled | pushed",
  "navSkeleton": [ { "label": "Treasury", "url": "…", "group": "Banking" } ],
  "frontier": ["<urls not yet visited>"],
  "visited": [ { "url": "…", "file": "004-treasury.json" } ],
  "notes": ["permission-gated: /admin returned 403 for this role"],
  "timings": {
    "mappers": { "startedAt": "2026-07-16T14:05:10Z", "endedAt": "2026-07-16T14:12:41Z" },
    "boundaries": { "startedAt": "2026-07-16T14:12:50Z", "endedAt": "2026-07-16T14:16:03Z" }
  }
}
```

`startedAt` must be UTC ISO with a `Z` suffix — it becomes the bundle's
`capturedAt`.

`timings` is the phase telemetry (SKILL "Timing telemetry"): one
`{ startedAt, endedAt }` per phase (`preflight`, `collect`, `patch`, `apply`,
`mappers`, `boundaries`, `crawl`, `synthesis`, `assemble`), stamped with real
`date -u` output as each phase turns over. Diagnostic only — nothing
validates or blocks on it.

`targetUrl` is **required only in refine mode** (it's the page you crawl). Omit
it in code-only runs rather than prompting the user — assembly derives the
bundle's `targetUrl` from `repoSlug`.

## screens/NNN-\<slug\>.json

`NNN` is a zero-padded visit counter; `<slug>` is a short kebab name.

```json
{
  "url": "https://app.example.com/v2/banking/treasury",
  "title": "Treasury",
  "trail": ["Banking", "Treasury"],
  "depth": 1,
  "digestLines": ["heading Treasury", "tab Positions", "…(≤ 24 lines)"],
  "tabs": ["Positions", "History"],
  "headings": ["Live rates", "Interest & fees"],
  "tableColumns": { "Positions": ["Cost basis", "Market value", "YTM"] },
  "actions": ["Buy", "Withdraw"],
  "statuses": ["Active", "Matured"],
  "detailRecordOf": "position",
  "emptyState": false
}
```

Only `url` is required; include what the page actually showed. `trail` is the
nav breadcrumb you clicked to get here — it becomes the information
architecture, so keep it accurate.

## transitions.jsonl

One JSON object per line: `{"fromUrl": "…", "action": "link: Treasury",
"toUrl": "…"}`. Append as you navigate; the assemble tool resolves URLs to
screen ids and drops what it can't resolve (it reports the count).
