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

The [December 7 archive](editions/2026-12-07.zip) contains this host’s original 19 files unchanged, including the original manifest. The current manifest covers the archived ZIP as a whole.
