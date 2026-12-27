# v2-js0.3-2026-12-27-r1

## December 27 update (r1): cloud thinking column corrected

This edition changes no score, cost, run or timing. It corrects one column of `cloud.csv` and adds a note to another.

- `thinking` now says `on (requested)` for all 26 cloud models. Editions up to `v2-js0.3-2026-12-26-r4` said `maker default`, and the field list said "always the maker's default". That was wrong: every request asked for thinking to be on and set no effort level. Not every reply shows thinking; [the record of the thinking setting (ZIP)](https://kingy.ai/wp-content/uploads/kingy-tests/kingy-scoreboard-cloud-thinking-394dbe626e87/Kingy-Scoreboard-cloud-thinking.zip) has the count for each model. [Correction](https://kingy.ai/corrections/#local-ai-scoreboard-cloud-thinking-2026-12-26).
- `reply_length_limit_tokens` is still 32768 for every cloud model. Its note now says that this is the limit our requests set, and that Grok 4.7's replies were not stopped at it: 17 of its 41 replies wrote more, thinking included. [Correction](https://kingy.ai/corrections/#local-ai-scoreboard-reply-limit-2026-12-26).

The same 26 values changed in the `cloud` list of `scoreboard.json`. Rows for home machines and rented cards, `cloud_runs.csv` and `cloud_providers.csv` are unchanged. Seven home and rented rows (Inkling 2 Mini and Ternary Bonsai 2.5 27B) also say `maker default`; this correction does not cover them. The archived December 7 files in `editions/` are unchanged and still say `maker default`. Under "Method and limits", the line about maker settings now says it means the home and rented rows.

Previous edition

# v2-js0.3-2026-12-26-r4

## December 26 update (r4): three more 64 GB Mac mini results, three repeats and a note on Qwen3.8 27B files

This edition adds three setups (81 runs), tested on December 25 and 26, 2026 UTC on the 64 GB Mac mini. Each test ran every job three times, and the Mac mini ran the checks too.

| Model | File | Score | Same file on the Lucy | Tokens a second | Average wait per job | Replies cut off | Engine version |
|---|---|---:|---:|---:|---:|---:|---|
| Mistral 5 Nano (3-bit) | UD-IQ3_XXS (3-bit) | 99.3 | not tested | 40.5 | 9.4 min | 6 of 46 | llama.cpp b13633 |
| Qwen3.8 27B (4-bit) | UD-Q4_K_M (4-bit) | 93.0 | 87.2 | 14.9 | 34.5 min | 13 of 53 | llama.cpp build 11538 |
| Nemotron 3.5 Bolt E4B (December 4 file) | Q4_K_M (4-bit) | 79.3 | not tested | 60.9 | 1.9 min | 0 of 85 | llama.cpp build 11538 |

- Mistral 5 Nano (3-bit) is Unsloth's 41.4 GB UD-IQ3_XXS file. It is not the 53.4 GB MXFP4 file behind the Lucy's 96.0, so the two scores do not compare the machines.
- Nemotron 3.5 Bolt E4B (December 4 file) is the file NVIDIA uploaded on December 4, 2026 (SHA-256 starts 813360d24b7a). Every other Nemotron row used NVIDIA's earlier file (c8af2b8aea10). In one budget tracker run it left out two names the instructions required, so that run passed 3 of 47 checks.
- Qwen3.8 27B (4-bit) finished the game in two of its three runs. In all six earlier runs of this file, on the Lucy and the RTX 4090, the game hit the reply limit.

### Three repeats, not counted in the ranking

We ran the 2-bit file of Qwen3.8 27B (UD-IQ2_S) again on three machines, with the same file, engine version and settings. The Mac minis marked their own repeats; the Lucy had marked the first tests. The published scores stay as they are, and the repeats are not rows in scores.csv or runs.csv.

| Machine | Published score | Repeat | Change | Repeat tested | Replies cut off in the repeat |
|---|---:|---:|---:|---|---:|
| Lucy AI Studio | 96.8 | 84.9 | -11.9 | December 24 to 26, 2026 | 12 of 57 |
| Mac mini (24 GB) | 81.2 | 93.6 | +12.4 | December 25 to 26, 2026 | 10 of 52 |
| Mac mini (16 GB) | 78.4 | 79.5 | +1.1 | December 23 to 24, 2026 | 16 of 64 |

Two of the three changes are larger than the tie line (10.2 points), in opposite directions; the 16 GB Mac mini scored almost the same twice. So two tests of this file on the same machine can differ by more than the tie line, and part of a gap between two machines may be the file's own swing. The Lucy repeat was paused and resumed once; one reply from the interrupted try, which had also hit the length limit, was discarded and that try was run again.

### Qwen3.8 27B files replaced in November

Unsloth replaced five of the six Qwen3.8 27B files we tested on its Hugging Face page (unsloth/Qwen3.8-27B-GGUF) on November 11 and 12, 2026 UTC. All our Qwen3.8 27B tests started after that, but used earlier copies of those five files. We have not tested the current ones, so we cannot say whether they score higher or lower. The 8-bit file has not changed. Checked December 26, 2026.

| File | Rows here | Tested file (SHA-256 starts) | File on that page now | Replaced |
|---|---:|---|---|---|
| UD-IQ2_S | 5 | 7897d2c5a5ce | f213bf4ff7dd | November 11, 2026 |
| UD-Q3_K_XL | 4 | 8c2a45ff85e7 | 7b20f0679da6 | November 12, 2026 |
| UD-Q4_K_M | 3 | 322e194ff797 | 1bce504dfecd | November 11, 2026 |
| UD-Q5_K_M | 1 | 2de73110cb25 | e2771d4c10c6 | November 11, 2026 |
| UD-Q6_K | 1 | c9c206812fbe | 6cac55f87601 | November 11, 2026 |
| Q8_0 | 1 | a680f44a0692 | a680f44a0692 | same file |

The tie line, the Lucy groups and every earlier score and timing are unchanged. The tie line is calculated from the published Lucy rows, and neither the new rows nor the repeats are among them.

This edition also adds `cloud_providers.csv`: which companies answered the 26 cloud models' requests through OpenRouter. It is the same file as in the separate download on the Scoreboard page. No cloud score changed.

Six folders in `evidence/` have the count of checks passed and the timing for all 27 runs of each new setup and each repeat, the speed of every reply, the memory samples and the setup. As with the rest of this dataset, they leave out the checks and the models' answers.

Previous edition

# v2-js0.3-2026-12-26-r3

## December 26 update (r3): a 6-bit Qwen3.8 27B and the first office PC result

This edition adds two setups (54 runs): one more file size on the Lucy and the first result from our office PC. Each test ran every job three times.

| Model | Machine | Score | Same file on the Lucy | Tokens a second | Average wait per job | Stopped at the 90-minute limit | Replies cut off | Engine version |
|---|---|---:|---:|---:|---:|---:|---:|---|
| Qwen3.8 27B (6-bit) | Lucy AI Studio | 83.5 | this row | 9.4 | 66 min | 0 of 27 runs | 20 of 61 | llama.cpp build 11538 |
| Qwen3 4B | Office PC | 30.7 | 51.9 | 2.6 | at least 77 min | 14 of 27 runs | 0 of 33 | llama.cpp b12611 |

Our test program waits up to 90 minutes for one reply, on every machine (60 minutes in the December 4 laptop pair). On the office PC some replies were still being written when that time ran out. Those runs keep the marks they had earned by then, which was usually none, so its score measures the machine's speed as well as the model.

Check these before comparing rows:

- `reply_seconds`, `writing_time_hours` and `tokens_per_second` cover finished replies only. A run that hit the limit on its first reply shows 0 seconds and 0 tokens. The office PC wait in the table above counts 90 minutes for each stopped reply, so it is a minimum. `failed_requests` in scores.csv counts the stopped replies, and `failure_note` in attempt-settings.csv marks the runs.
- For the office PC row, `replies` counts finished replies.
- The office PC ran release b12611. The Lucy row for the same file ran on build 11538.
- Each machine checked its own replies.

The tie rule is unchanged, but it is calculated from every Lucy file. With 24 files instead of 23, the tie line is still 10.2 points (it moves from 10.21 to 10.16 before rounding). Qwen3.8 27B (6-bit) joins Group 2. No earlier score, timing or group changed. `jobs.csv` has the recalculated swings.

Two folders in `evidence/` have the count of checks passed and the timing for all 27 runs of each new setup, the speed of every finished reply and the setup. As with the rest of this dataset, they leave out the checks and the models' answers.

Previous edition

# v2-js0.3-2026-12-26-r2

## December 26 update (r2): Qwen3.8 27B 2-bit on the 32 GB Mac mini

This edition adds one setup (27 runs), tested from December 25 to 26, 2026 UTC. The Mac mini ran the model and the checks, with the same check files (same job fingerprints) as most earlier rows.

| Model | Machine | Score | Same file on the Lucy | Tokens a second | Average wait per job | Replies cut off | Engine version |
|---|---|---:|---:|---:|---:|---:|---|
| Qwen3.8 27B (2-bit) | Mac mini (32 GB) | 83.7 | 96.8 | 12.5 | 54.8 min | 19 of 66 | llama.cpp build 11538 |

The score is outside the tie line (10.2 points) of the same file on the Lucy. The same file also scored below that line on the 16 GB and 24 GB Mac minis (78.4 and 81.2). We do not know why.

An earlier run of this file on the same Mac, on December 12 and 13, 2026, is not in this dataset. One of its 27 tries lost its connection to the model, so it has no full score. Counting that try as zero gives 91.7, and counting it as full marks gives 95.4. Both runs are in the results file linked from https://kingy.ai/blog/best-local-ai-models-32gb/.

Three tries in this run ended with no answer and scored zero: two animated titles and one budget tracker.

The tie line, the Lucy groups and every earlier score and timing are unchanged. The tie line is calculated from Lucy files, and the new row is not on the Lucy.

One folder in `evidence/` has the count of checks passed and the timing for all 27 runs, the speed of every reply, the memory samples and the setup. As with the rest of this dataset, it leaves out the checks and the model's answers.

Previous edition

# v2-js0.3-2026-12-26-r1

## December 26 update (r1): five more home-machine results

This edition adds five setups (135 runs), tested from December 23 to 25, 2026 UTC. Each test ran every job three times. The machine that ran the model also ran the checks, with the same check files (same job fingerprints) as most earlier rows.

| Model | Machine | Score | Same file on the Lucy | Tokens a second | Average wait per job | Replies cut off | Engine version |
|---|---|---:|---:|---:|---:|---:|---|
| Glimmer 1.5 30B (4-bit) | Mac mini (64 GB) | 99.3 | 99.3 | 17.5 | 12.9 min | 0 of 43 | llama.cpp b13633 |
| Qwen4 35B A3B (2-bit, IQ2_XXS) | Mac mini (24 GB) | 96.5 | 94.1 | 47.9 | 5.9 min | 3 of 43 | llama.cpp b13633 |
| Qwen3.8 27B (3-bit) | Mac mini (32 GB) | 90.8 | 91.7 | 9.3 | 67.8 min | 18 of 58 | llama.cpp build 11538 |
| Ternary Bonsai 2.5 27B | Gaming laptop | 90.5 | 86.7 | 9.3 | 57.0 min | 11 of 56 | llama.cpp b13633 |
| LFM2.5 24B A2B | Mac mini (64 GB) | 65.9 | 76.0 | 110.3 | 2.9 min | 13 of 59 | llama.cpp build 11538 |

All five score within 10.2 points, the tie line, of the same file on the Lucy, so we do not read those gaps as real. LFM2.5 24B A2B is the closest call: about 10 points below its Lucy row, just inside the line.

Check these before comparing rows:

- Qwen4 35B A3B is Unsloth's 23.4 GB UD-IQ2_XXS file. It ran on the 24 GB Mac mini because one large table (per_layer_token_embd) was mapped from the SSD and kept out of graphics memory, with the options --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU. The Lucy row for this file did not use those options.
- Ternary Bonsai 2.5 27B ran on release b13633 on the laptop and b12611 on the Lucy. The other four files ran on the same llama.cpp version as their Lucy rows.
- Some tries ended with no complete file and scored only what they earned: one video cut from Bonsai on the laptop, and one budget tracker and two video cuts from LFM2.5 on the 64 GB Mac mini.
- In one budget tracker run from Bonsai on the laptop, our checker stopped early and reported 30 of the 47 checks. The missing checks count as failed, as in the other runs where this happened.

The tie line, the Lucy groups and every earlier score and timing are unchanged. The tie line is calculated from Lucy files, and none of the new rows is on the Lucy.

Five folders in `evidence/` have the count of checks passed and the timing for all 27 runs of each new setup, the speed of every reply, the memory samples and the setup. As with the rest of this dataset, they leave out the checks and the models' answers.

Previous edition

# v2-js0.3-2026-12-25-r1

## December 25 update (r1): Hy4.1 Flash on the Lucy

This edition adds one setup (27 runs): Tencent's Hy4.1 Flash on the Lucy AI Studio, tested on December 24 and 25, 2026 UTC on llama.cpp release b13681. It ran every job three times, and the checks ran on the same machine with the same check files (same job fingerprints) as most earlier rows.

| Model | Machine | Score | Tokens a second | Average wait per job | Replies cut off |
|---|---|---:|---:|---:|---:|
| Hy4.1 Flash | Lucy AI Studio | 96.2 | 15.2 | 31.8 min | 9 of 51 |

Check these before comparing rows:

- The file is the IQ4_XS version made by Xylolabs (122.6 GB in two parts), not a file from Tencent. We have not tested Tencent's own GGUF files.
- The file is larger than the share of memory our fit rule allows on a 128 GB machine. It ran because one large table (per_layer_token_embd) was mapped from the SSD and kept out of graphics memory, with the options --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU. No other Lucy row used those options.
- It ran on a newer llama.cpp release (b13681) than any other row.
- One of the three game runs was cut off partway through the file and passed 4 of 28 checks. The other two passed all 28.

The tie rule is unchanged, but it is calculated from every Lucy file. With 23 files instead of 22, the tie line is still 10.2 points (it moves from 10.17 to 10.21 before rounding). Thirteen Lucy files are now tied at the top instead of twelve. No earlier score, timing or group changed. `jobs.csv` has the recalculated swings.

The folder `evidence/hy4.1-flash-iq4xs-lucy-2026-12-25` has the count of checks passed and the timing for all 27 runs, the speed of every reply, the memory samples and the setup. As with the rest of this dataset, it leaves out the checks and the model's answers.

Previous edition

# v2-js0.3-2026-12-24-r5

## December 24 update (r5): five more home-machine results

This edition adds five setups (135 runs), tested on December 23 and 24, 2026 UTC on llama.cpp release b13633. Each test ran every job three times. The machine that ran the model also ran the checks, with the same check files (same job fingerprints) as the earlier rows.

| Model | Machine | Score | Same file on the Lucy | Tokens a second | Average wait per job | Replies cut off |
|---|---|---:|---:|---:|---:|---:|
| Glimmer 1.5 30B (4-bit) | Mac mini (24 GB) | 99.3 | 99.3 | 8.7 | 25.2 min | 0 of 43 |
| Flint v1.1 40B A2.5B | Mac mini (64 GB) | 91.3 | 92.3 | 63.6 | 6.7 min | 2 of 52 |
| Inkling 2 Mini | Gaming laptop | 99.1 | 98.7 | 24.7 | 12.9 min | 2 of 53 |
| LFM2.5 24B A2B | Gaming laptop | 70.1 | 76.0 | 65.2 | 4.6 min | 8 of 63 |
| Qwen4 35B A3B (2-bit, IQ2_XXS) | Lucy AI Studio | 94.1 | this row | 63.0 | 5.7 min | 8 of 49 |

The four files that also ran on the Lucy score within 10.2 points, the tie line, of their Lucy rows, so we do not read those gaps as real.

Check these before comparing rows:

- The new Lucy row is Unsloth's UD-IQ2_XXS file of Qwen4 35B A3B (23.4 GB in two parts). The Lucy's other Qwen4 row is the 35.2 GB UD-Q4_K_M file, which ran on llama.cpp commit 74e7f44. Their scores (94.1 and 95.3) are a tie. The llama.cpp version differs as well as the file, so the speeds do not compare the files alone.
- On the laptop, Inkling 2 Mini and LFM2.5 24B A2B ran on b13633. On the Lucy they ran on b12611 and build 11538.
- Some tries have no complete answer and scored only what they earned: one budget tracker and one video cut from LFM2.5 on the laptop, and one video cut from Qwen4 on the Lucy.

The tie rule is unchanged, but it is calculated from every Lucy file. With 22 files instead of 21, the pooled standard deviation moves from 5.0 to 5.1 points and the tie line from 10.0 to 10.2. Twelve Lucy files are now tied at the top instead of eleven. No earlier score, timing or group changed. `jobs.csv` has the recalculated gaps and swings.

Five folders in `evidence/` have the count of checks passed and the timing for all 27 runs of each new setup, the speed of every reply, the memory samples and the setup. As with the rest of this dataset, they leave out the checks and the models' answers.

Previous edition

# v2-js0.3-2026-12-24-r4

## December 24 update (r4): Glimmer 1.5 30B on a rented 24 GB graphics card

This edition adds two setups (54 runs): the 3-bit and 4-bit files of Glimmer 1.5 30B on an NVIDIA GeForce RTX 4090 (24 GB), rented by the hour from RunPod's secure cloud. Both ran on December 24, 2026 UTC. The model files (same SHA-256), jobs, checks, context, reply limit, sampling settings and llama.cpp release (b13633) are the same as in the Lucy rows. The card used a build for NVIDIA with 8 processor threads. The rented machine only ran the model; the checks ran on the Lucy.

| Model file | Score, RTX 4090 | Score, Lucy | Tokens a second, RTX 4090 | Tokens a second, Lucy | Average wait per job, RTX 4090 | Average wait per job, Lucy | Replies cut off, RTX 4090 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Glimmer 1.5 30B (3-bit), 12.6 GB | 99.1 | 99.8 | 71.8 | 18.6 | 3.0 min | 10.9 min | 0 of 44 |
| Glimmer 1.5 30B (4-bit), 15.7 GB | 99.8 | 99.3 | 53.2 | 14.0 | 4.4 min | 16.1 min | 0 of 46 |

All four scores are inside the 10.0-point tie line, so we do not rank them. What changed is speed. Peak card memory, from nvidia-smi samples about every 10 seconds, was 10.9 GiB for the 3-bit file and 15.3 GiB for the 4-bit file.

The folders `evidence/glimmer1.5-30b-ista-iq3xxs-rtx4090-2026-12-24` and `evidence/glimmer1.5-30b-meta-q4k-rtx4090-2026-12-24` have the count of checks passed and the timing for all 27 runs of each file (reply_seconds is waiting for replies; attempt_seconds is the whole attempt, without grading), the speed of every reply, the card memory samples and the setup. As with the rest of this dataset, they leave out the checks and the models' answers.

This edition also corrects two summary fields in `scoreboard.json`: edition r3 still gave the tie line there as 10.5 points and the pooled standard deviation as 5.2. The right values, already used everywhere else in r3, are 10.0 and 5.0. No earlier score, group or timing changed.

Previous edition

# v2-js0.3-2026-12-24-r3

## December 24 update (r3): Flint 40B A2.5B re-tested on the Lucy

This edition replaces one row: Flint 40B A2.5B on the Lucy AI Studio. Kingy ran all nine jobs again, three times each, on December 24, 2026 UTC, with the same model file (same SHA-256), jobs, context, reply limit and sampling settings. The llama.cpp version changed from build 12458 to release b13633, the version that Flint v1.1 ran on, so the two Lucy rows can now be compared on the same version. The Lucy's graphics driver was also updated between the two tests. This is a new test of the same model file, not a change to the model.

| Flint 40B A2.5B on the Lucy | November 19 to 24, build 12458 | December 24, b13633 |
|---|---:|---:|
| Score | 93.9 | 94.5 |
| Tokens a second | 53.6 | 62.4 |
| Average wait per job | 5.4 min | 5.0 min |
| Replies cut off | 1 of 55 | 1 of 56 |

The score gap is far inside the tie line, so it is not a real difference in quality. Single jobs moved more, in both directions.

The tie rule is unchanged. It is calculated from the runs of every Lucy file, so replacing these runs moves the tie line from 10.5 to 10.0 points. No file changed group: the same eleven files are tied at the top. `jobs.csv` has the recalculated gaps and swings. No other row changed.

The folder `evidence/flint-q4km-lucy-2026-12-24` has the count of checks passed and the timing for all 27 runs (reply_seconds is waiting for replies; attempt_seconds is the whole attempt, without grading), the speed of every reply, and the November row and runs that this edition replaces. As with the rest of this dataset, it leaves out the checks and the models' answers.

Previous edition

# v2-js0.3-2026-12-24-r2

## December 24 update: eight new results and a marking correction

This edition adds eight setups (216 runs) and an eleventh machine, a Mac mini with Apple's M6 chip and 32 GB of shared memory. All eight ran on December 23 and 24, 2026 UTC. Each test ran every job three times, and the machine that ran the model also marked it, with the same check files (same job fingerprints).

| Model | Machine | Score | Same file on the Lucy | Tokens a second | Replies cut off | Engine version |
|---|---|---:|---:|---:|---:|---|
| Glimmer 1.5 30B (4-bit) | Mac mini (32 GB) | 99.6 | 99.3 | 9.0 | 0 of 45 | llama.cpp b13633 |
| gpt-oss-20b | Mac mini (32 GB) | 95.2 | 88.3 | 47.2 | 1 of 114 | llama.cpp build 11538 |
| Qwen3 4B | Mac mini (32 GB) | 47.7 | 51.9 | 37.0 | 5 of 50 | llama.cpp build 11538 |
| Glimmer 1.5 30B (3-bit) | Gaming laptop | 99.3 | 99.8 | 9.6 | 0 of 41 | llama.cpp b13633 |
| Flint v1.1 40B A2.5B | Gaming laptop | 93.0 | 92.3 | 48.7 | 4 of 50 | llama.cpp b13633 |
| Qwen3.6 35B A3B (Unsloth) | Gaming laptop | 92.3 | not tested there | 49.3 | 1 of 47 | llama.cpp b13633 |
| Mistral 5 Nano | Lucy AI Studio | 96.0 | this row | 31.5 | 8 of 48 | llama.cpp b13633 |
| Flint v1.1 40B A2.5B | Lucy AI Studio | 92.3 | this row | 61.8 | 2 of 52 | llama.cpp b13633 |

Check these before comparing rows:

- The laptop's Qwen3.6 35B A3B is Unsloth's UD-Q4_K_M file. The Lucy row (85.7) is Ollama's Q4_K_M file. They have different fingerprints and different model_id values, so the gap is not a machine difference.
- Flint v1.1 (flint-v1.1-q4km) is a newer model than Flint 40B A2.5B (flint-q4km). They are separate rows.
- The three new laptop setups ran on llama.cpp b13633. The five earlier laptop setups in the main group ran on b12199.
- Three of the eight tests stopped and picked up again: Mistral 5 Nano once, Qwen3 4B on the 32 GB Mac mini once, and Glimmer 1.5 on the laptop twice. Every counted reply is in the server log. Downtime is not timed.
- Other work read files on the laptop's disk during part of its Flint v1.1 test, so that speed may be slightly low.

### Budget tracker correction

Three budget tracker checks refused a correct price when an app showed the date straight after it with no space, for example "$1,250.002026-12-02". The price was right, so the checks now accept it. Kingy re-marked every saved budget tracker run under the main rules, from the notes each check had saved, with no new model calls. That covers 63 local or rented setups and 25 cloud models. The other cloud model, Claude Opus 5.5, already had full marks in all three runs. Eleven run scores went up and none went down. Ten nine-job scores change:

| Model | Machine | Before | After |
|---|---|---:|---:|
| Glimmer 1.5 30B (3-bit) | Lucy AI Studio | 99.5 | 99.8 |
| Qwen3.8 27B (2-bit) | Lucy AI Studio | 96.3 | 96.8 |
| Flint 40B A2.5B | Lucy AI Studio | 93.7 | 93.9 |
| gpt-oss-20b | Lucy AI Studio | 88.1 | 88.3 |
| gpt-oss-20b | Rented RTX 5080 | 95.0 | 95.2 |
| Qwen3 8B | Rented RTX 5080 | 73.9 | 74.1 |
| Glimmer 1.5 30B (3-bit) | Mac mini (16 GB) | 99.3 | 99.6 |
| Glimmer 1.5 30B (3-bit) | Mac mini (24 GB) | 99.3 | 99.6 |
| gpt-oss-20b | Mac mini (24 GB) | 91.0 | 91.3 |
| gpt-oss-20b | Mac mini (64 GB) | 93.2 | 93.3 |

No cloud score changed. The December 4 laptop pair keeps its original rules and scores.

### Tie line and groups

The tie rule is unchanged. It is calculated from every Lucy file, now 21, and still comes to 10.5 points. Mistral 5 Nano and Flint v1.1 join the top group on the Lucy, so eleven files are tied there. No earlier file changed group. The correction moved two pairs of Lucy files across the tie line: Inkling 2 Mini and gpt-oss-20b are now tied with each other (10.4 points apart), and the 2-bit and 5-bit files of Qwen3.8 27B no longer are (10.6 points apart). `jobs.csv` has the recalculated gaps and swings.

Previous edition

# v2-js0.3-2026-12-24-r1

## December 23 results on a 64 GB Mac mini

This edition adds a tenth machine: a Mac mini with Apple's M5 Pro chip and 64 GB of shared memory. Five model files ran all nine jobs three times, which is 135 more runs. Four finished on December 23, 2026 UTC. Glimmer 1.5 finished early on December 24 UTC.

| Model | Thinking | Score | Same file on the Lucy | Tokens a second | Engine version |
|---|---|---:|---:|---:|---|
| Glimmer 1.5 30B (3-bit) | on | 99.3 | 99.5 | 19.0 | llama.cpp b13633 |
| Gemma 4 31B | on | 97.6 | 92.5, with thinking off | 12.9 | llama.cpp build 11538 |
| Qwen4 35B A3B | on | 95.7 | 95.3 | 55.8 | llama.cpp b13633 |
| gpt-oss-20b | medium | 93.2 | 88.1 | 77.0 | llama.cpp build 11538 |
| Flint 40B A2.5B | on | 91.5 | 93.7 | 62.9 | llama.cpp build 12458 |

All five scores are within the 10.5-point tie line of each other, so they are not ranked.

Three things to check before comparing rows:

- Gemma 4 31B ran with thinking on here and off on the Lucy. Both rows use the model_id gemma4-31b-q4km. Use the thinking column to tell them apart, and do not read the gap as a machine difference.
- Qwen4 35B A3B used llama.cpp release b13633 here and commit 74e7f44 on the Lucy.
- The checks for Glimmer 1.5, Qwen4 and gpt-oss-20b ran on the Mac mini itself. The checks for Flint and Gemma 4 31B ran on the Lucy, as for most earlier rows. The checks are the same, with the two checks dropped on December 11 left out.

Two runs were interrupted. gpt-oss-20b stopped once and picked up again. Gemma's first file search stopped partway because of memory pressure. Its first 15 replies were kept and the unanswered request was sent again. The failed request and about 33 minutes of downtime are not timed.

All earlier rows, the tie line (10.5 points) and the Lucy groups are unchanged.

Previous edition

# v2-js0.3-2026-12-23-r3

## December 23 Glimmer 1.5 results on two Mac minis

This edition adds ISTA-DASLab's 12.6 GB IQ3_XXS file of Glimmer 1.5 30B on the 16 GB and 24 GB M6 Mac minis. It is the same file as on the Lucy, on the same llama.cpp release (b13633), with the same settings. That is 54 more runs, all measured on December 23, 2026 UTC. Both setups score 99.3, against 99.5 on the Lucy. No reply was cut off.

The checks for these two setups ran on each Mac mini. For the earlier Mac mini setups they ran on the Lucy. The check files are the same (same job fingerprints).

gpt-oss-20b failed to fit on the 16 GB Mac mini on an older llama.cpp build (11538). It has not been tried again there on b13633, so the two results do not compare the files alone.

All earlier rows, the tie line (10.5 points) and the Lucy groups are unchanged.

Previous edition

# v2-js0.3-2026-12-23-r2

## December 23 Glimmer 1.5 results

Two new setups on the Lucy AI Studio: Meta's Glimmer 1.5 30B as ISTA-DASLab's 12.6 GB IQ3_XXS file and as Meta's own 15.7 GB INT4 Q4_K file. They add 54 runs, all measured on December 23, 2026 UTC on llama.cpp release b13633, with extra-high (xhigh) reasoning requested, Meta's default. The scores are 99.5 and 99.3.

The tie rule is unchanged, but it is calculated from every Lucy file. With 19 files instead of 17, the tie line moves from 11.1 to 10.5 points. gpt-oss-20b on the Lucy moves from the top group to Group 2. Its score is still 88.1, but Glimmer raised the top score, which leaves it 11.5 points behind, outside both the old line and the new one. No other score or group changed. `jobs.csv` has the recalculated gaps and swings.

Previous edition

# v2-js0.3-2026-12-23-r1

## Context and reproducibility

[Settings](settings.csv) covers all 56 local and rented setups. [Evidence by attempt](attempt-settings.csv) distinguishes 1,358 server-log matches from 154 dated launch records. The window and reply cap are different settings. See the [data dictionary](SETTINGS.md) for reasoning, sampling, seeds, runtime flags and missing information. Both tables are in settings.json and scoreboard.json. This edition keeps all existing scores, timings and grading editions.

Previous edition

# v2-js0.3-2026-12-22-r2

## December 22 reply counts

On the M4 Pro MacBook Pro, Kingy recorded 107 gpt-oss-20b requests. One failed before returning a reply. One of the 106 timed replies reached the 16,384-token limit. Generation averaged 70.1 tokens per second. The score remains 89.5.

The original `replies` field retains 107 for compatibility. For this row, divide `replies_cut_off` by `completed_replies`. The four new fields in `scores.csv` and `scoreboard.json` are `requests`, `completed_replies`, `timed_replies` and `failed_requests`. A completed reply includes a response that reached the token limit. Blank CSV cells and JSON nulls mean we have not verified that breakdown for the row. They do not mean zero.

The previous release was `v2-js0.3-2026-12-22-r1`. Its run times and all original scores remain unchanged.

## Earlier release v2-js0.3-2026-12-22-r1

## December 22 run times

`runs.csv` and its JSON equivalent now include `reply_seconds`, `output_tokens` and `tries` for all 1,512 local and rented runs. They come from the saved logs of the same runs. No scores, checks, engine versions or summary figures changed, and there were no new model calls. Cloud runs do not have these fields.

To get the average wait per job shown on the [Scoreboard](https://kingy.ai/local-ai-scoreboard/), average `reply_seconds` over a configuration's 27 runs and divide by 60. Times depend on the machine and the engine version, so check both before comparing. The December 4 pair used separate settings, so keep its times apart too.

In four gpt-oss-20b file-search runs (`job_id` `tools`: run 1 on the MacBook Pro and all three on the rented RTX 4090), the model server stopped with an error partway because it could not read a tool call the model wrote. These runs count in the scores as they ended. Their time and tokens cover only the replies before the error, so they look shorter than a full run.

If the connection to the model dropped, our test program sent the same request again. Only the attempt that got a reply is timed. Runs that were set aside and run again are not included.

Existing columns stay in order and the three new columns come last. That release followed v2-js0.3-2026-12-20-r1.

## December 20 file-search correction

The grader now accepts a labelled service total following the week range and a zero-padded opening time with the correct effective date. The search task still has 17 counted checks. We checked the saved results of all 240 file searches in the December 11 group. Two run scores change, both for gpt-oss-20b MXFP4 on the 24 GB M6 Mac mini (Thinking · Medium requested). Runs 1 and 3 rise from 14 to 15 and 15 to 16 out of 17. The job rises from 90.2 to 94.1 and the nine-job score from 90.6 to 91.0. The folder contained 38 files. The separate December 4 laptop comparison retains its original rules and scores. No new generation, timing change or change to the tie line.

The grading date identifies the common rules used to review the 80 configurations. Existing measurement dates stay intact. The December 20 release followed v2-js0.3-2026-12-18-r1.

## December 18 engine metadata

Compared with the December 16 edition, the December 18 release added `engine_name`, `engine_version` and `engine_source` to 56 local and rented results and their 1,512 runs in CSV and JSON. Existing columns stay in order, including `llama_cpp_build`. Historical versions come from the test setup. The data dictionary identifies the evidence for each setup. That release preserved all scores, timings, cloud data and archived files.

## December 16 grading update

This correction keeps Scoreboard v2 and job set 0.3. The measurements, job versions and nine-job weighting are unchanged. The [grading correction](https://kingy.ai/corrections/#local-ai-scoreboard-rescore-2026-12-11) applies to 80 configurations. Two historical laptop rows use the original settings and checks.

| Comparison with December 7 | Changed | Same | Added |
|---|---:|---:|---:|
| Local and rented | 46 | 1 | 9 |
| Cloud | 24 | 2 | 0 |

Of 1,971 existing runs, 438 have revised check totals for landing page and file search. The nine added configurations contribute 243 runs. No previously published configuration was removed. The largest displayed change is +1.3 points for gpt-oss-20b on the rented RTX 5080. The top eight on Lucy remain tied.

### December 16 compatibility notes

All existing CSV columns retain their positions. The score and run tables append grading_edition. The local summary also appends second_file_sha256_first12 and total_run_seconds. The job table appends dec4_laptop_hidden_checks. Use the checks_total in each individual run. The JSON export adds cloud_runs. Existing task IDs are unchanged.

The [December 7 archive](editions/2026-12-07.zip) contains this host’s original 19 files. On December 24, 2026, one disclosure sentence in four of them was changed to name a role instead of a person, and the archive’s own checksums were recalculated. No result in it changed. The current manifest covers the archived ZIP as a whole.
