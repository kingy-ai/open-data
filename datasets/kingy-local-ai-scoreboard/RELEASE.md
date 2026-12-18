# v2-js0.3-2026-12-18-r1

## Engine metadata

Compared with the December 16 edition, this release adds `engine_name`, `engine_version` and `engine_source` to 56 local and rented results and their 1,512 runs in CSV and JSON. Existing columns stay in order, including `llama_cpp_build`. Historical versions come from the test setup. The data dictionary identifies the evidence for each setup. All scores, timings, cloud data and archived files are unchanged.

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
