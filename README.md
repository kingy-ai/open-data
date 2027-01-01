# Kingy Open AI Data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23962530.svg)](https://doi.org/10.5281/zenodo.23962530)

Kingy AI publishes data on AI prices, launches, shutdowns and deadlines, model tests, GPU rental prices and robotics benchmarks. [Choose a dataset](https://kingy.ai/data/).
Credit the source and mark changes. Kingy data uses **CC BY 4.0** except where a record specifies different terms. AWS-derived summaries marked **CC BY-SA 4.0** carry ShareAlike terms. Keep each record’s licence and attribution.

Current release: **2026-12** (data as of 2026-12-02). Files on the main branch can change between monthly releases. Use a release tag or record the commit and file name for a reproducible citation.

| Dataset | What it holds | Canonical tracker |
|---|---|---|
| [Kingy AI Price Index](datasets/kingy-ai-price-index/README.md) | 37 editions through January 2027, 695 rows. Of 692 verified entries with a source and checksum, 586 have an archive link. Two prices are absent and one tier assignment is withheld. [January research and experimental indices](https://kingy.ai/ai-price-index/research/2027-01/r1/) | [https://kingy.ai/ai-price-index/](https://kingy.ai/ai-price-index/) |
| [Kingy AI Launch Tracker](datasets/kingy-ai-launch-tracker/README.md) | 402 records. 277 have a launch date in 2026. The chart uses publication dates for 3 more, bringing its total to 280. Launch dates and company names can be missing. | [https://kingy.ai/ai-launches/](https://kingy.ai/ai-launches/) |
| [Kingy AI Shutdowns and Deadlines](datasets/kingy-ai-shutdowns-and-deadlines/README.md) | 25 retained shutdown facts plus 495 lifecycle notices (453 dated, 42 undated), with separate direct/cloud routes, source evidence and review holds. | [https://kingy.ai/tools/ai-deadlines/](https://kingy.ai/tools/ai-deadlines/) |
| [Kingy Local AI Scoreboard](datasets/kingy-local-ai-scoreboard/README.md) | Job set 0.3 as of 2026-12-31. 110 local or rented setups (2,970 runs) and 26 cloud models (702 runs). Grade the December 4, 2026 laptop pair separately. Includes the December 7 archive and job set 0.2. | [https://kingy.ai/local-ai-scoreboard/](https://kingy.ai/local-ai-scoreboard/) |
| [Kingy AI Robotics Benchmark Tracker](datasets/kingy-robotics-benchmarks/README.md) | Can general AI models run robots? Hand-checked RoboDojo (simulation), RoboArena (real robots, head-to-head) and RoboTwin 2.0 (robot-trained policies) results, each marked official, unranked, provisional, maker-run or paper-only, with the source and the text it was read from. | [https://kingy.ai/robotics-benchmarks/](https://kingy.ai/robotics-benchmarks/) |
| [Kingy AI GPU Rental Price Tracker](datasets/kingy-gpu-rental-prices/README.md) | Hourly GPU rental offers with provider, price type, region and observation time. For live capacity or a binding quote, check with the provider. | [https://kingy.ai/gpu-prices/](https://kingy.ai/gpu-prices/) |

`datasets/stats.json` holds **AI by the Numbers**: 33 figures computed from these files, each with its value, as-of date, source URL and a one-line "how computed".

**Interim update, December 29, 2026.** The update adds launch records and GPU observations. Facts counts are from December 22. See each figure’s own date. The [December 2 release](https://github.com/kingy-ai/open-data/tree/v2026-12) retains the original 395 launches and 399 deadlines.

## Files

Use the README, schema and SHA-256 manifest in each dataset folder. CSV and JSON files can organize or group fields differently. The launch chart uses publication dates where launch dates are missing.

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

The current lifecycle files track 495 notices. Reproduce and validate them with the scripts in `scripts/`; their own fetch/review timestamps remain intact. Other dataset snapshots retain their original dates.
