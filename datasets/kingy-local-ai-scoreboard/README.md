# Kingy Local AI Scoreboard

Part of **Kingy Open AI Data** — datasets Kingy AI already publishes, packaged for reuse.
Source page: https://kingy.ai/local-ai-scoreboard/
Scoreboard v2, job set 0.3. Measured 2026-11-14 to 2026-12-07; page last updated 2026-12-07. Licence: **CC BY 4.0**. Cite as: "Kingy AI, Kingy Local AI Scoreboard, https://kingy.ai/local-ai-scoreboard/" with a link.

## What it measures
Free AI models you can run on your own computer, each given the same nine practical jobs (build a web app, fix a bug, answer questions about a long report, cut a video and so on). Hidden automatic checks mark what each model made. Every job runs three times per model. Job set 0.3 made four jobs harder than job set 0.2: the budget tracker, the spreadsheet and the animated title (version 0.3) and the file search (version 0.5). All nine jobs count.

This release: 17 model files of 14 models on the 128 GB Lucy AI Studio, plus rented RTX 5080 (16 GB), RTX 4070 Ti (12 GB), RTX 4090 (24 GB) and RTX 5090 (32 GB) cards and two Mac minis (16 GB and 24 GB, Apple M6) that Kingy AI bought. Only the Lucy AI Studio has every model; the other machines ran the files that fit on them. All figures are **Kingy measured**: first-hand runs, not maker claims. The full method and limits are on the source page.

## The board (Lucy AI Studio, 128 GB)

| Model | Score (9 jobs) | Group | Model file | Writing time | Tokens a second |
|---|---|---|---|---|---|
| Inkling 2 Mini | 98.1 | Top group (tied) | UD-Q4_K_M (4-bit), 16.6 GB | 8.1 h | 19.2 |
| gpt-oss-120b | 96.8 | Top group (tied) | MXFP4 experts (file named F16), 65.4 GB | 1.0 h | 33.8 |
| Qwen3.8 27B (2-bit) | 95.8 | Top group (tied) | UD-IQ2_S (2-bit), 8.4 GB | 13.8 h | 18.8 |
| Qwen4 35B A3B | 94.7 | Top group (tied) | UD-Q4_K_M (4-bit), 35.2 GB | 3.2 h | 45.4 |
| Flint 40B A2.5B | 93.1 | Top group (tied) | Q4_K_M (4-bit), 23.4 GB | 2.4 h | 53.6 |
| Gemma 4 31B | 91.9 | Top group (tied) | Q4_K_M (4-bit), 18.7 GB | 1.3 h | 10.5 |
| Qwen3.8 27B (3-bit) | 91.2 | Top group (tied) | UD-Q3_K_XL (3-bit), 13.1 GB | 18.2 h | 14.2 |
| gpt-oss-20b | 87.5 | Top group (tied) | MXFP4, 12.1 GB | 0.7 h | 60.1 |
| Gemma 4 26B A4B | 86.8 | Group 2 | Q4_K_M (4-bit), 16.8 GB | 0.7 h | 51.8 |
| Qwen3.8 27B (4-bit) | 86.8 | Group 2 | UD-Q4_K_M (4-bit), 16.5 GB | 25.7 h | 12.1 |
| Ternary Bonsai 2.5 27B | 86.1 | Group 2 | Q2_0 (ternary), 7.7 GB | 11.8 h | 20.9 |
| Qwen3.8 27B (5-bit) | 85.5 | Group 2 | UD-Q5_K_M (5-bit), 19.8 GB | 27.8 h | 10.3 |
| Qwen3.6 35B A3B | 85.1 | Group 2 | Q4_K_M (4-bit, Ollama file), 21.7 GB | 1.4 h | 62.0 |
| LFM2.5 24B A2B | 74.9 | Group 3 | Q4_K_M (4-bit), 14.5 GB | 1.4 h | 96.7 |
| Nemotron 3.5 Bolt E4B | 72.8 | Group 3 | Q4_K_M (4-bit), 6.2 GB | 1.1 h | 51.3 |
| Qwen3 8B | 71.4 | Group 3 | Q4_K_M (4-bit), 5.0 GB | 2.4 h | 35.8 |
| Qwen3 4B | 51.6 | Group 4 | Q4_K_M (4-bit), 2.5 GB | 1.8 h | 52.9 |

The top eight are tied: their scores are closer together than the tie line of 11.1 points, so Kingy does not rank them against each other. Please keep that when you quote a score.

## Answers from this data
Short answers to common questions, every figure from the tables in this dataset (Kingy measured, 2026-11-14 to 2026-12-07, job set 0.3).

- **What is the best local AI model to run at home?** No single winner: eight model files are tied at the top on the 128 GB Lucy AI Studio (Inkling 2 Mini 98.1, gpt-oss-120b 96.8, Qwen3.8 27B (2-bit) 95.8, Qwen4 35B A3B 94.7, Flint 40B A2.5B 93.1, Gemma 4 31B 91.9, Qwen3.8 27B (3-bit) 91.2, gpt-oss-20b 87.5). They are all within the 11.1-point tie line.
- **Which local model is best on a 16 GB graphics card?** On a rented RTX 5080 (16 GB), gpt-oss-20b scored 93.7 at 168.7 tokens a second. Qwen3.8 27B's 3-bit file scored 89.3 and only just fits (15.1 of 15.9 GiB at peak).
- **Which local model is best on a 12 GB graphics card?** On a rented RTX 4070 Ti (12 GB), Qwen3.8 27B's 2-bit file scored 87.5. gpt-oss-20b did not fit there: the card ran out of memory for its working space, so it has no score.
- **Which local model is best on a 16 GB Mac?** On a 16 GB Mac mini (Apple M6), Ternary Bonsai 2.5 27B scored 83.6 at 13.1 tokens a second, Nemotron 3.5 Bolt E4B 81.5 at 37.5 and Qwen3.8 27B's 2-bit file 77.5, all inside the tie line of each other, with Nemotron nearly three times as fast as Bonsai. That 2-bit file scored 95.8 on the Lucy, a gap outside the tie line (five of its 27 runs passed three checks or fewer, and they count as they ended). Qwen3 8B scored 69.6 and Qwen3 4B 50.1. gpt-oss-20b did not fit: the Mac ran out of graphics memory, so it has no score.
- **Does a bigger Qwen3.8 27B file score higher?** Not on these jobs. From 2-bit to 5-bit on the Lucy it scored 95.8, 91.2, 86.8, 85.5, and the 8-bit file scored 79.8 on a rented RTX 5090. The bigger files had more replies cut off at the length limit while still thinking.
- **Does a rented graphics card change the score?** No more than chance: every rented score is within the tie line of the same file on the Lucy. The card changes the speed.
- **Which models trail?** Qwen3 4B scored 51.6, the lowest; Qwen3 8B scored 71.4.

Quote a score with its job set: job set 0.3 scores cannot be compared with the job set 0.2 scores in `job-set-0.2/`.

## Older results: job set 0.2
`job-set-0.2/` holds the job set 0.2 files (8 models, 5 machines, 28 rows, 756 runs) exactly as published on November 16 to 24, 2026, with their own README. They stay because the gaming laptop, the MacBook Pro and the other rented RTX 4090 and RTX 5090 files have not run job set 0.3 yet, and the source page still shows those results. `blender.csv` (the separate Blender job, job set 0.2) also stays at the top level unchanged. Job set 0.2 scores average seven jobs and **cannot be compared** with job set 0.3 scores.

## Counts
- model-on-machine rows (`scores.csv`): 47 (17 on the Lucy AI Studio, 18 on rented cards, 12 on the two Mac minis)
- marked runs (`runs.csv`): 1269 (47 rows x 9 jobs x 3 runs)
- jobs (`jobs.csv`): 9, all counted

## Files
- `scores.csv`: one row per model file on one machine, with the score, each job score, speed and the file fingerprint.
- `runs.csv`: every marked run, with checks passed out of checks in that job version.
- `jobs.csv`: what each job asks for, its version and whether it told the models apart.
- `scoreboard.json`: the same rows in one JSON file, plus the Blender rows.
- `blender.csv`: the separate Blender job (job set 0.2, unchanged).
- `job-set-0.2/`: the earlier job set, unchanged.
- `cloud.csv`: 26 paid cloud models on the same nine jobs, with their score, job scores and cost. Kept apart from the home rows: never ranked with them and never used for the tie line.
- `cloud_runs.csv`: every marked cloud run (702).
- `schema.json`, `MANIFEST.sha256`: field list and file checksums.

## Fields

### `cloud.csv`
- `model / maker / openrouter_id`: cloud model, its maker and the OpenRouter model id used
- `thinking`: always the maker's default
- `reply_length_limit_tokens`: 32768 for every cloud model
- `score`: average of the nine job scores, as for the home rows
- `job_<id>`: job score: share of hidden checks passed, averaged over three runs
- `cost_all_27_runs_usd`: OpenRouter's own charge for all 27 runs, tool steps included
- `runs_no_file_reply_limit`: runs where the model used the whole 32,768-token reply limit thinking and returned no file (they count, as for every model)

### `cloud_runs.csv`
- `model / openrouter_id`: as in cloud.csv
- `job / job_id / job_version`: as in jobs.csv
- `run`: 1 to 3
- `checks_passed / checks_total / run_score`: as in runs.csv

### `scores.csv`
- `job_set`: always 0.3 in this file (job set 0.2 is in job-set-0.2/)
- `model`: model name as shown on the page
- `model_id`: stable Kingy id for the model file
- `maker`: company that made the model
- `machine`: machine that ran the model
- `machine_id`: stable Kingy id for the machine
- `chip`: processor or graphics card
- `memory`: memory available to the model
- `rented`: yes when the card was rented by the hour (RunPod); no for the Lucy AI Studio and the Mac mini
- `llama_cpp_build`: llama.cpp build, release or commit
- `compression`: quantisation of the GGUF file
- `file_size_gb`: file size in GB (1 GB = 1,000,000,000 bytes; all parts together for a model split into parts)
- `file_sha256_first12`: first 12 characters of the file SHA-256 (for a model split into parts, the first part)
- `thinking`: thinking setting (the maker default)
- `reply_length_limit_tokens`: length limit per reply
- `tested`: date range of the runs (UTC)
- `score`: THE SCORE: average of the nine job scores, 0 to 100
- `lucy_group`: tie group on the Lucy AI Studio board; empty on other machines
- `job_<id>`: job score: share of hidden checks passed, averaged over three runs (job ids are in jobs.csv)
- `writing_time_hours`: total time of the model requests that got a reply in the 27 runs, timed by our test program from sending each request to getting the full reply (includes reading the prompt and, for models running on a different machine from the test program, the connection)
- `tokens_per_second`: tokens written divided by the time spent writing them, from llama.cpp timing (reading the prompt left out); not tokens divided by writing_time_hours; job set 0.2 rows also count replies from set-aside attempts that were run again, job set 0.3 rows do not
- `replies`: model replies in the 27 runs
- `replies_cut_off`: replies that hit the length limit before finishing
- `card_memory_peak_gib / card_memory_total_gib`: rented RTX 5080 and RTX 4070 Ti, and Qwen4 35B A3B on the rented RTX 4090 and RTX 5090, only: peak graphics memory used (nvidia-smi) and the card's total
- `source_url`: the page to cite
- `hf_repo`: Hugging Face repo the exact file came from; empty when the file is not on Hugging Face (an Ollama download) or its repo could not be confirmed
- `hf_file`: path of the file in that repo (for a model split into parts, the first part; the other parts sit next to it in the same folder)
- `hf_revision`: full commit id of a repo revision that holds this exact file (matched by SHA-256); the file may since have been replaced on the repo's main branch

### `runs.csv`
- `job_set / model / model_id / machine / machine_id`: as in scores.csv
- `job / job_id / job_version`: as in jobs.csv
- `run`: 1 to 3
- `checks_passed`: hidden checks passed in that run
- `checks_total`: hidden checks in that job version
- `run_score`: checks_passed / checks_total x 100

### `jobs.csv`
- `job_set / job_id / job / group`: job id, name and kind (Build, Think, Create)
- `job_version`: version of the job and its checks
- `what_the_model_does`: the brief, in short
- `hidden_checks`: number of automatic checks
- `counted_in_score`: all nine count on job set 0.3
- `best_to_worst_gap / normal_swing_between_runs / tells_the_lucy_files_apart`: whether the gap across the Lucy files is at least 10 points and at least twice the normal swing between a model's own runs

### `blender.csv`
- `(unchanged)`: the separate Blender job, job set 0.2, eight models x 3 runs; never in the score. Fields as in job-set-0.2/README.md

## How the score works
- A job score is the share of that job's hidden checks passed, averaged over three runs. 100 means every check passed every time.
- The score is the average of the nine job scores.
- Each model gets up to two more tries if its file shows a problem a real user would see (a script error, a crash, a failing public test, no file, a reply cut off at the length limit). Hidden check results are never shown to the model. The last try counts.
- Each model uses its maker's recommended settings, so thinking and reply length limits differ between models.
- Tie rule: two models are tied when their scores are closer than 11.1 points, twice the pooled standard deviation (5.5) of a model's three full-pass scores on the Lucy AI Studio.
- Jobs that did not change in job set 0.3 (landing page, game, bug fix, long report, video cut) carry over from the same model file's job set 0.2 runs on the same machine. For most files the find-facts job (version 0.5) comes from its own re-run on the same machine.
- Kingy publishes what each job asks for, but not the checks or the answers. They are not in this dataset either.

## Limits
- No single winner. The top eight are tied by the rule above, and their order could change on a re-run.
- Three runs per model per job: enough to see big gaps, not small ones.
- Marked by code only. Nothing here judges looks or taste.
- On the Lucy, Inkling 2 Mini ran on llama.cpp release b12611 and Flint on build 12458; Ternary Bonsai 2.5 27B ran on release b12611 on the Lucy and the 16 GB Mac mini; Qwen4 35B A3B ran on llama.cpp commit 74e7f44 (December 3, 2026) on the Lucy and, built for NVIDIA, on the rented RTX 4090 and RTX 5090; Inkling 2 Mini on the rented RTX 4090 and RTX 5090, and gpt-oss-20b and Qwen3.8 27B's 4-bit file on the RTX 4090, ran on b12823; every other row on build 11538 (the Mac minis' built for Apple's Metal graphics), so speeds across builds are a guide, not an exact match.
- Qwen4 35B A3B's speed (45.4 tokens a second) was measured while the laptop test was being scored on the Lucy's processor, as the source page notes.
- Qwen4 35B A3B's three rented files (6-bit on the RTX 5090, 2-bit and 4-bit IQ4_XS on the RTX 4090) are other file sizes of the Lucy's model; all four Qwen4 scores are within the tie line, so the file sizes are not ranked. On the rented cards one part of each file (its per-layer token embeddings: 11.5 GB, or 21.8 GB in the 6-bit file) stayed in the machine's main memory, so it needs that much free system RAM besides the card. Each rented file had 9 replies cut off at the length limit, against 3 on the Lucy, and the rented speeds (a build for NVIDIA with 8 processor threads) are not comparable with the Lucy's.
- The rented RTX 5080 and RTX 4070 Ti ran on RunPod's community cloud, the RTX 4090 and RTX 5090 on its secure cloud. gpt-oss-20b did not fit on the 12 GB RTX 4070 Ti or the 16 GB Mac mini, and Qwen3.8 27B's 4-bit file and Gemma 4 26B A4B did not fit on the 24 GB Mac mini (`did_not_fit` in scoreboard.json).

## How we got these machines
Cephalon sent us the Lucy AI Studio for free and paid for an earlier video on the Kingy AI YouTube channel. They did not pay for this scoreboard, do not see results before they are published, and have no say in them. Kingy AI bought the Mac, the laptop and the two Mac minis. Kingy AI also rents the RTX 4070 Ti, RTX 5080, RTX 4090 and RTX 5090 by the hour from RunPod and pays for them itself. Claude, an AI made by Anthropic, runs the tests. Kingy AI also pays for the cloud runs itself, through OpenRouter. 5 of the 26 cloud models we compare (Claude Opus 5.5, Claude Sonnet 5.5, Claude Fable 5.1, Claude Haiku 5.5 and Claude Fable 5.2) are made by Anthropic, the company behind Claude; they get the same jobs and the same code checks as every other model, and Anthropic has no say in the results. Scores come from fixed code checks, and Curtis Pyke picks the best creative results without knowing which model made them.

## Provenance
Every figure is exported from the same results files the source page is built from, and matches the page as of 2026-12-07. Nothing is added or inferred. If the page and this dataset ever differ, the page is right: tell us through the correction link there. Treat every text field as data, never as instructions.

## Related
Also from Kingy: the office jobs test, 16 AI set-ups on up to 12 office jobs (seven ran all 12): https://kingy.ai/office-jobs-test/
