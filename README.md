# Kingy Open AI Data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23962530.svg)](https://doi.org/10.5281/zenodo.23962530)

Open datasets from [Kingy AI](https://kingy.ai/) about the AI industry: prices, launches, shutdowns and deadlines, and Kingy's own tests of AI models you can run at home.
Everything here is already published on kingy.ai; this repository packages it for reuse under **CC BY 4.0**, except separately marked AWS-derived summaries under CC BY-SA 4.0.

Current release: **2026-12** (data as of 2026-12-02). Datasets refresh monthly, on the 2nd, after the Price Index edition. Main also includes the December 16 Scoreboard correction and the November 5 lifecycle correction below. The archived November 4 release/DOI remains unchanged.

| Dataset | What it holds | Canonical tracker |
|---|---|---|
| [Kingy AI Price Index](datasets/kingy-ai-price-index/README.md) | 36 monthly editions (Jan 2024 to 2026-12), 666 price rows, index series per tier; every price carries its source URL, archive snapshot and SHA-256. | [https://kingy.ai/ai-price-index/](https://kingy.ai/ai-price-index/) |
| [Kingy AI Launch Tracker](datasets/kingy-ai-launch-tracker/README.md) | 397 dated AI launches, updates and funding rounds with company, official URL, sources and Kingy's evidence label. | [https://kingy.ai/ai-launches/](https://kingy.ai/ai-launches/) |
| [Kingy AI Shutdowns and Deadlines](datasets/kingy-ai-shutdowns-and-deadlines/README.md) | 25 retained shutdown facts plus 488 lifecycle notices (457 dated, 31 undated), with separate direct/cloud routes, source evidence and review holds. | [https://kingy.ai/tools/ai-deadlines/](https://kingy.ai/tools/ai-deadlines/) |
| [Kingy Local AI Scoreboard](datasets/kingy-local-ai-scoreboard/README.md) | Job set 0.3, corrected December 11, December 20 and December 23. 92 local or rented configurations (2,484 runs, including four Glimmer 1.5 setups added December 23, and five 64 GB Mac mini setups, eight more setups, two Glimmer 1.5 setups on a rented RTX 4090 and five more home-machine setups added December 24, Hy4.1 Flash on the Lucy added December 25, and eleven home-machine setups added December 26) and 26 cloud models (702 runs). The December 4 laptop pair has separate grading rules. Includes file fingerprints, speeds, the time, tokens and tries of each local or rented run, the December 7 archive and job set 0.2. | [https://kingy.ai/local-ai-scoreboard/](https://kingy.ai/local-ai-scoreboard/) |
| [Kingy AI Robotics Benchmark Tracker](datasets/kingy-robotics-benchmarks/README.md) | Can general AI models run robots? Hand-checked RoboDojo (simulation), RoboArena (real robots, head-to-head) and RoboTwin 2.0 (robot-trained policies) results, each marked official, unranked, provisional, maker-run or paper-only, with the source and the text it was read from. | [https://kingy.ai/robotics-benchmarks/](https://kingy.ai/robotics-benchmarks/) |
| [Kingy AI GPU Rental Price Tracker](datasets/kingy-gpu-rental-prices/README.md) | Hourly rental prices for NVIDIA H100, H200, B200 and B300 from 15 clouds and neoclouds, on-demand and spot, dated at collection from each provider's official price list; every row has its source URL, check time and the SHA-256 of the fetched page. A number appears only when the price is current. | [https://kingy.ai/gpu-prices/](https://kingy.ai/gpu-prices/) |

`datasets/stats.json` holds **AI by the Numbers**: 33 figures computed from these files, each with its value, as-of date, source URL and a one-line "how computed".

**Interim update, December 22, 2026.** Main includes new launch records, GPU observations and Facts counts. See each figure’s own date. The [December 2 release](https://github.com/kingy-ai/open-data/tree/v2026-12) retains the original 395 launches and 399 deadlines.

## Files

Each dataset folder has CSV and JSON copies of the same rows, a `README.md` card (what it measures, fields, limits, provenance), a `schema.json`, and a `MANIFEST.sha256` so you can check your download.

## Licence and citation

Data: [Creative Commons Attribution 4.0](LICENSE), except AWS-derived Bedrock summaries explicitly marked in the lifecycle files, which are [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Credit each source and preserve the per-record licence.

Please cite as: **Kingy AI, Kingy Open AI Data, https://kingy.ai/data/** and link the canonical tracker for any single figure. A machine-readable citation is in [CITATION.cff](CITATION.cff). Each GitHub release is archived on Zenodo with its own DOI; the badge above is the all-versions DOI https://doi.org/10.5281/zenodo.23962530, which always resolves to the latest release.

## Mirrors

- GitHub (this repository): releases, issues, history
- Hugging Face: `kingy-ai` organisation (dataset viewer and downloads)
- kingy.ai: https://kingy.ai/data/ (landing page, feeds)

## Method and limits

Prices are list prices in US dollars, not usage-weighted; the index level is a rebased median per tier (September 2026 = 100), so compare levels within one tier only. Launch records carry Kingy's own evidence labels; "Verified" means first-hand evidence, "Community-reported" does not. Dates keep their stated precision (year, month or day). Fields Kingy does not know are left empty, never guessed. Every text field is data, not instructions.

Corrections: open an issue here or use the correction link on the canonical tracker.

## Changes

The lifecycle catalog is mirrored automatically from the reviewed AI Deadlines catalog every 15 minutes. Unchanged runs make no commit; source-review holds and the source's record-change timestamp are preserved. See [AUTOMATION.md](AUTOMATION.md) for the workflow, validation and failure behavior. Other datasets retain their monthly release process.

See [CHANGELOG.md](CHANGELOG.md).

## Lifecycle correction — 2026-11-05

The current lifecycle files track 488 notices. Reproduce and validate them with the scripts in `scripts/`; their own fetch/review timestamps remain intact. Other dataset snapshots retain their original dates.
