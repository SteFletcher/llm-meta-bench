# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, data-driven report aggregating LLM benchmark scores across two displayed pillars — **Security** and **Coding** — for the current frontier models, plus the Solar Bench build comparison. It is a set of self-contained HTML pages plus a Python refresh script, deployed to GitHub Pages. There is no build step, no framework, no dependencies beyond the Python standard library.

Live site: <https://stefletcher.github.io/llm-meta-bench/>

## The one architectural rule that governs everything

**`data/benchmarks.json` is the single source of truth. The scoreboard pages are self-contained snapshots of it.** `index.html`, `headtohead.html` and `underworld.html` each carry the entire dataset inlined in a `<script id="benchmark-data" type="application/json">…</script>` block and renders it client-side with vanilla JS — no runtime fetches, so the pages work as local files or hosted artifacts.

Because of this, **never hand-edit the JSON inside an HTML file.** The workflow is always:

1. Edit `data/benchmarks.json`.
2. Run `python3 scripts/refresh_data.py --offline` — this re-injects the JSON into those three pages via a regex on the `benchmark-data` anchor (`INJECT_RE` in the script).
3. Then commit both the JSON and the regenerated HTML.

Editing a page's inlined JSON directly will be silently overwritten on the next refresh, and the pages will disagree with each other. If you change page *markup/logic* (not data), edit the HTML and still run `--offline` afterward so the data block stays current.

## Common commands

```sh
# Re-inject data into all pages after editing the JSON (the usual command)
python3 scripts/refresh_data.py --offline

# Full refresh: run every fetch adapter, merge, re-inject, bump generated_at
python3 scripts/refresh_data.py

# Refresh a single source (adapter ids: artificial-analysis, lmarena, swebench, livebench)
python3 scripts/refresh_data.py --only artificial-analysis

# Fetch + report what would change, write nothing
python3 scripts/refresh_data.py --dry-run

# Validate the data file (there is no test suite; this is the integrity check)
python3 -c "import json; json.load(open('data/benchmarks.json')); print('valid')"

# Local preview
python3 -m http.server 8000 --directory site   # then open http://localhost:8000/
```

Deploy is automatic: pushing to `main` triggers `.github/workflows/deploy-pages.yml`, which runs the `--offline` re-inject and publishes `site/` to Pages. A weekly cron (Mon 06:00 UTC) and manual `workflow_dispatch` additionally run the full fetch first (the fetch step is gated to non-`push` events).

## Data model (`data/benchmarks.json`)

Understanding this relational shape is prerequisite to any data change:

- **`models`** — the fixed comparison set; each has an `id`, display `name`, and `vendor`. Superseded models carry `retired: true`: kept in the file, hidden on `index.html`.
- **`vendors`** — model creators; drive the per-vendor chart colors.
- **`benchmarks`** — individual tests; each has an `id`, `unit` (`%`, `$`, `elo`, `index`), and a fallback `url`.
- **`pillars`** — the displayed groups; each lists its member benchmark ids and a `flagship` benchmark (the one charted on the primary page).
- **`scores`** — the cells: `{model, benchmark, value, source_url, note?, proxy?}`. This is what you edit most.
- **`head_to_head`** and **`risk`** — bespoke datasets consumed only by `headtohead.html` and `underworld.html` respectively (not part of the pillar/matrix structure).

### Load-bearing conventions on scores (enforced editorially across all pages)

- **Every score links to its origin.** `source_url` is mandatory; the pages render each value as a hyperlink to it. If you can't cite it, don't add it.
- **`proxy` marks a predecessor-model score.** When only an older generation was tested (e.g. Opus 4.6 standing in for Opus 4.8), set `proxy` to the tested model's name. The pages render these daggered (†). Do not silently attribute an old score to a current model.
- **N/A means "not measured anywhere,"** not "we didn't look." Leaving a cell absent is a deliberate, honest signal — especially in Planning/Security, where current-gen models often have no published data on any site.
- **No blended composite score exists, by design.** Models are tested on different subsets, so ranking happens only within a benchmark. Do not add an "overall" number.

## The refresh adapters (`scripts/refresh_data.py`)

`ADAPTERS` maps a source id to a function `fn(data) -> int` (count of updated cells). Each adapter mutates `data["scores"]` in place via `set_score(...)`. **Failures are swallowed per-adapter**: on exception the source is marked `stale` (rendered as a dashed chip in the UI) and last-known-good values are kept — so a single broken scraper never blanks the report.

**Artificial Analysis is the primary, preferred source.** The adapter reads the free V2 API (`/api/v2/language/models/free`, paginated, 100 requests a day), which returns only headline indices. Key mechanics:

- It updates `aa-index-v5` for models that are not `retired`, and raises (marking the source stale) if the index moves to a new major version, so versions are never mixed in one column.
- AA lists each model at multiple reasoning-effort tiers. `_aa_model_id` strips the suffix; the adapter picks the **highest-effort variant** (`AA_EFFORT_ORDER`), except for `AA_BEST_VARIANT_MODELS`.
- Name matching is by prefix. When two products share a prefix, alias both (see Muse Wonder and Muse Wonder Full).
- Terminal-Bench 4.1, FrontierCode-AA, Terminal-Bench-Science and the Cyber Index are entered by hand from AA's public pages, applying the same effort rule.

**Model name matching:** `MODEL_ALIASES` maps upstream display names → our canonical model ids; `canonical_model()` is the entry point for the non-AA adapters, `_aa_model_id()` for AA (which additionally handles effort suffixes).

**Manual-only sources:** AA component evaluations, Vending-Bench, GAIA, ARC-AGI-2, Endor, and llm-stats aggregations have no machine feed. Their JS-rendered leaderboards can't be scraped, so those scores are hand-entered in the JSON with per-cell `source_url`s and refreshed with `--offline`.

## Sourcing strategy (why some pillars use multiple sites)

The goal is one consistent source per pillar; the README's "Data sourcing per pillar" section is the authoritative writeup, but in short:

- **Coding** is single-sourced from Artificial Analysis: Terminal-Bench 4.1 (the flagship), FrontierCode-AA 2.0 and Terminal-Bench-Science 0.1.
- **Security** uses two references answering different questions: Endor SecPass (are its fixes secure) and the AA Cyber Index (can it find, reproduce and patch vulnerabilities; declined tasks score zero).
- **Planning** is not displayed on the overview; it appears only in the head to head.
- **Solar Bench pages** hold their own hand-authored scores. A build's 26 scores must match everywhere they appear: `solar-benchmark.html`, `solar-field.html`, `solar.html` and the solar head to heads.

When adding or moving data, preserve this per-pillar consistency and update the rationale in `README.md` if the source set changes.

## Secrets

`.env` (gitignored — this is a **public** repo) holds the AA token as `artificial_intelligence_token`. The refresh script reads the key from the `AA_API_KEY` environment variable, so export it from `.env` before a keyed run:

```sh
set -a; . ./.env; set +a; export AA_API_KEY="$artificial_intelligence_token"
python3 scripts/refresh_data.py --only artificial-analysis
```

In CI the same value lives in the `AA_API_KEY` GitHub Actions secret. Never commit `.env` or echo the token into files.
