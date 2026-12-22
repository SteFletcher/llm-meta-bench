# llm-meta-bench

**Live report: <https://stefletcher.github.io/llm-meta-bench/>**

Aggregates LLM benchmark scores across the major public leaderboards into a
single-slide scoreboard, plus focused model comparisons and Solar Bench's
same-prompt implementation assessment. Claude Opus 5.6 is included in both the
public benchmark board and the thirteen-build Solar Bench field.

Deployed to GitHub Pages by
[`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml) on
every push to `main`, plus a weekly scheduled data refresh (Mondays 06:00 UTC;
set an `AA_API_KEY` repo secret to enable the Artificial Analysis adapter).

## Layout

```
data/benchmarks.json    canonical data store (sources, models, pillars, scores, insights)
scripts/refresh_data.py refresh script — fetches sources, merges, re-injects
site/index.html         PRIMARY: Coding / Security comparison (single slide)
site/headtohead.html    Opus 5.6 vs GPT-6.3 Astra, pillar by pillar
site/solar-benchmark.html  Solar Bench scoring, all 13 builds and 26 criteria
site/solar.html         Solar Bench top-three visual comparison
site/solar-field.html   Solar Bench intent-loss gallery
site/opus56-vs-gpt6.html   Solar Bench: Opus 5.6 vs GPT-6 Astra
site/gpt6-vs-fable51.html  Solar Bench: Fable 5.1 vs GPT-6 Astra
site/fable-vs-fable.html   Solar Bench: Fable 5 → Fable 5.1
site/underworld.html    Risk assessment: uncensored open-weight models
```

The primary page groups a deliberately small metric set into two pillars
(Coding: Terminal-Bench 4.1, FrontierCode-AA 2.0, Terminal-Bench-Science 0.1 ·
Security: Endor SecPass, Artificial Analysis Cyber Index). Every score cell hyperlinks to its data
origin (`source_url` per score in the JSON).
Predecessor-model scores are shown daggered (†, `proxy` field); sourcing and
comparison caveats are explained inline.

As of 22 December 2026, Claude Opus 5.6 leads Terminal-Bench 4.1 and
FrontierCode-AA 2.0, and GPT-6.3 Astra leads Terminal-Bench-Science. Opus 5.6
has no published security result; its Security cells show Opus 5.5, daggered.
Superseded models stay in the JSON with `retired: true` and are not displayed.

The published pages are fully self-contained: the JSON payload is inlined into a
`<script id="benchmark-data" type="application/json">` block, so they work as
local files or hosted artifacts with no runtime fetches.

## Data sourcing per pillar

The goal is one consistent source per pillar. Artificial Analysis provides the
complete Coding view. Security uses two sources because they answer genuinely
different questions.
Every individual score links to its own origin, and predecessor-generation
security scores are daggered (†) with the tested model named.

- **Coding — single source (Artificial Analysis).** Artificial Analysis stopped
  publishing its Coding Index, so the pillar shows three evaluations it runs
  itself, with Terminal-Bench 4.1 as the flagship and no composite. Each cell is
  the model's highest published effort; Grok shows its best tier. Benchmark
  versions get separate ids, because scores do not compare across versions.

- **Planning — retired from the overview (2026-09-07).** Artificial Analysis
  retired the Agentic Index page, so the pillar's flagship metric is no longer
  published for any model and could never be filled for a newly released one.
  Rather than show a pillar that is permanently half-empty, the overview now
  runs on Coding and Security. GDPval-AA v2 and τ³-Banking still refresh and
  their scores are retained in `data/benchmarks.json`, so restoring the pillar
  is a matter of putting the entry back in `pillars` — but it needs a flagship
  that is still published.

- **Security — two references, by design (different questions).** Endor Labs
  SecPass measures whether a model's vulnerability fixes are secure, shown at its
  best published harness. The Artificial Analysis Cyber Index measures finding,
  reproducing and patching vulnerabilities. Tasks a provider declines on safety
  grounds score zero there, so it reflects policy as well as capability. Cybench
  was dropped when CoTool deprecated it for training-data contamination.

**Why Security still has N/A cells:** neither board has run every current
model. An N/A means "not publicly measured," not a zero.

## Refreshing the data

```sh
python3 scripts/refresh_data.py            # fetch + merge + inject
python3 scripts/refresh_data.py --offline  # re-inject after hand-editing the JSON
python3 scripts/refresh_data.py --dry-run  # fetch and report, write nothing
python3 scripts/refresh_data.py --only swebench,lmarena
```

- Set `AA_API_KEY` to enable the Artificial Analysis adapter. The free API
  returns only the Intelligence Index, so the Coding evaluations and the Cyber
  Index are entered by hand from the public pages.
- LMArena, SWE-bench, and LiveBench adapters scrape/fetch public endpoints and
  will need occasional maintenance as those sites change.
- Endor Labs has no stable machine-readable feed — update `data/benchmarks.json` by hand and re-run with
  `--offline`.
- Any adapter failure keeps the last known-good values and marks the source
  `stale` (rendered as a dashed chip on the slide footer).

## Pages

- **Primary comparison** (`index.html`) — two headline charts, a compact
  sortable matrix of five key metrics, and focused interpretation on the right
  rail. Every score is a hyperlink to its origin.
- **Head to head** (`headtohead.html`) — Claude Opus 5.6 vs GPT-6.3 Astra on
  Coding, Security and Planning, at max effort. Security is N/A for both.
- **Solar Bench** (`solar-benchmark.html`) — thirteen implementations of one
  identical simulator brief, scored on 16 required delivery criteria and ten
  implicit-intent probes. GPT-6 Astra leads at 9.6, with Claude Opus 5.6 at 9.5.
  Opus 5.6 was scored by the model that built it; the page says so.
- **Solar top three** (`solar.html`) — GPT-6 Astra, Opus 5.6 and Fable 5.1
  compared through Earth captures, scores and trade-offs.
- **Intent-loss gallery** (`solar-field.html`) — all thirteen Earth outcomes,
  evidence provenance and implicit-intent scores.
- **Solar head to heads** — `opus56-vs-gpt6.html`, `gpt6-vs-fable51.html` and
  `fable-vs-fable.html`.
- **Risk assessment** (`underworld.html`) — uncensored open-weight models, with a
  December 2026 update from the Cyber Index.
