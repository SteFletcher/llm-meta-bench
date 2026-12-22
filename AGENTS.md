# llm-meta-bench Agent Instructions

This project aggregates LLM benchmark scores across major public leaderboards into a single comprehensive scoreboard.

## Project Overview

The llm-meta-bench project provides a unified view of LLM performance across two displayed domains:
- **Security**: Endor SecPass and the Artificial Analysis Cyber Index
- **Coding**: Terminal-Bench 4.1, FrontierCode-AA 2.0, Terminal-Bench-Science 0.1

It also hosts the Solar Bench pages, which compare builds of one identical brief.

## Key Files and Structure

```
data/benchmarks.json     # Canonical data store (sources, models, pillars, scores, insights)
scripts/refresh_data.py  # Refresh script — fetches sources, merges, re-injects
site/index.html          # PRIMARY: Security / Coding comparison (single slide)
site/methodology.html    # How each pillar is scored, benchmark by benchmark
site/headtohead.html     # Opus 5.6 vs GPT-6.3 Astra across 3 pillars
site/underworld.html     # Risk assessment: uncensored open-weight LLMs vs frontier attack capability
```

## Data Structure

The core data is stored in `data/benchmarks.json` which contains:
- **Sources**: Benchmark providers with their URLs and methods
- **Vendors**: Model creators (Anthropic, OpenAI, Google, etc.)
- **Models**: Specific LLMs being compared with vendor affiliations
- **Pillars**: The displayed categories (Security, Coding)
- **Benchmarks**: Individual tests within each pillar
- **Scores**: Actual performance data with source URLs and notes

## Workflow

### Refreshing Data
```sh
python3 scripts/refresh_data.py              # fetch + merge + inject
python3 scripts/refresh_data.py --offline    # re-inject after hand-editing the JSON
python3 scripts/refresh_data.py --dry-run    # fetch and report, write nothing
python3 scripts/refresh_data.py --only swebench,lmarena
```

### Environment Variables
- `AA_API_KEY` - Set to enable the Artificial Analysis adapter

## Key Features

- **Self-contained pages**: All HTML files include the JSON data inline, so they work as local files or hosted artifacts with no runtime fetches
- **Automated refresh**: Scheduled weekly updates (Mondays at 06:00 UTC) plus manual triggers
- **Data reliability**: Failed adapters keep last known-good values and mark sources as stale
- **Transparency**: Each score links to its data origin, and predecessor model scores are shown with daggered notation

## Documentation

- [Methodology](site/methodology.html) - Detailed explanation of how benchmarks are scored
- [Head-to-Head Comparison](site/headtohead.html) - Claude Opus 5.6 vs GPT-6.3 Astra
- [Underworld Risk Assessment](site/underworld.html) - Risk assessment of uncensored models

## Development Notes

The project is designed to be fully self-contained, making it easy to work with locally. The refresh script handles fetching data from various sources and merging them into the canonical JSON file.

### Adapter Types
- **auto**: Automatically fetches data from APIs or web scraping
- **auto-with-key**: Requires API key for access (e.g., Artificial Analysis)
- **manual**: Data must be entered by hand

### Key Adapters
- Artificial Analysis API (requires AA_API_KEY)
- LMArena (Chatbot Arena) - Crowd-sourced pairwise Elo
- SWE-bench Verified/Pro - Human-reviewed GitHub issues
- Terminal-Bench 4.1 (via Artificial Analysis, entered by hand) - Agentic terminal task benchmark
- LiveBench/LiveCodeBench - Contamination-resistant rolling releases
- Humanity's Last Exam (Scale/CAIS) - Frontier academic knowledge
- Endor Labs Agent Security League - Real-world vulnerability-fix tasks
- Tau2-bench (Sierra, via Artificial Analysis) - Multi-turn tool-use agents
- Vending-Bench 2 (Andon Labs) - Simulated year running a vending business
- GAIA (Princeton HAL) - General assistant tasks in the HAL scaffold
- Artificial Analysis Cyber Index (entered by hand) - Finding, reproducing and patching vulnerabilities

## Implementation Details

The refresh script (`scripts/refresh_data.py`) is designed to be robust:
- It handles failures gracefully by keeping last known-good values and marking sources as stale
- It supports multiple modes: fetch + merge + inject, offline re-injection, and dry-run
- It uses a mapping system for model aliases to ensure consistent naming across different sources
- It includes proper error handling and logging throughout the process

## Website Pages

All HTML pages are designed to be self-contained:
- `index.html`: Main comparison page showing the two pillars (Security, Coding)
- `methodology.html`: Detailed explanation of how each benchmark is scored
- `headtohead.html`: Head-to-head comparison between Claude Opus 5.6 and GPT-6.3 Astra
- `underworld.html`: Risk assessment of uncensored open-weight LLMs vs frontier attack capability

Each page includes the JSON data inline in a `<script id="benchmark-data" type="application/json">` block, making them work as local files or hosted artifacts with no runtime fetches.