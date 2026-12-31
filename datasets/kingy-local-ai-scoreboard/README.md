# Kingy Local AI Scoreboard

[Live results and methods](https://kingy.ai/local-ai-scoreboard/) · Scoreboard v2 · Job set 0.3 · Edition `v2-js0.3-2026-12-31-r1` · CC BY 4.0

## December 31 update (r1): ten more home-machine results

This edition adds ten setups (270 runs), tested from December 24 to 31, 2026 UTC. Each test ran every job three times, and the machine that ran the model also ran the checks. No earlier score, group or timing changed.

| Model | Machine | Score | Same file on the Lucy | Tokens a second | Average wait per job | Replies cut off | Engine version |
|---|---|---:|---:|---:|---:|---:|---|
| Qwen3.8 27B (2-bit, November 11 file) | Mac mini (16 GB) | 84.7 | not tested there | 12.2 | 48.7 min | 15 of 60 | llama.cpp build 11538 |
| Ternary Bonsai 2.5 27B | Mac mini (24 GB) | 95.2 | 86.7 | 13.3 | 36.6 min | 10 of 55 | llama.cpp b12611 |
| Gemma 4 26B A4B | Mac mini (32 GB) | 86.8 | 87.4 | 44.0 | 1.5 min | 0 of 126 | llama.cpp build 11538 |
| Inkling 2 Mini | Mac mini (64 GB) | 95.5 | 98.7 | 19.0 | 19.8 min | 3 of 57 | llama.cpp b12611 |
| Qwen3.8 27B (2-bit) | Mac mini (64 GB) | 90.7 | 96.8 | 19.9 | 23.5 min | 9 of 52 | llama.cpp build 11538 |
| Gemma 4 26B A4B | Mac mini (64 GB) | 88.7 | 87.4 | 66.8 | 0.9 min | 1 of 122 | llama.cpp build 11538 |
| Qwen3.8 27B (3-bit) | Mac mini (64 GB) | 79.2 | 91.7 | 16.2 | 38.9 min | 19 of 56 | llama.cpp build 11538 |
| Qwen4 35B A3B (2-bit, IQ2_XXS) | Gaming laptop | 87.1 | 94.1 | 59.1 | 6.8 min | 11 of 52 | llama.cpp b13633 |
| Nemotron 3.5 Bolt E4B (December 4 file) | Office PC | 73.6 | not tested there | 4.4 | 29.8 min | 0 of 91 | llama.cpp b12611 |
| Qwen3 8B | Office PC | 45.8 | 69.4 | 2.0 | at least 83 min | 0 of 60 | llama.cpp b12611 |

- Eight of the ten files also ran on the Lucy. Six scored inside the 10.0-point tie line of their Lucy score. Two did not: Qwen3 8B on the office PC and Qwen3.8 27B (3-bit) on the 64 GB Mac mini.
- Qwen3 8B on the office PC ran out of time. The office PC has no graphics card, and 11 of its 27 runs were stopped because one reply took more than 90 minutes. Those runs keep the marks they had earned by then. `failure_note` in attempt-settings.csv marks them, and `reply_seconds` leaves the stopped replies out, so the wait in the table above adds 90 minutes for each and is a minimum.
- Qwen3.8 27B (3-bit) scored 79.2 on the 64 GB Mac mini and 90.0 to 92.9 on the four other machines that ran the same file. We ran the whole test again there with the same file, engine version and settings: it scored 81.3, with 20 of 58 replies cut off. The first score stays as the published one. The repeat is not a row in scores.csv or runs.csv; its counts and timings are in `evidence/`. We do not know why both are low.
- Qwen3.8 27B (2-bit, November 11 file) is the version of UD-IQ2_S that Unsloth put up on November 11, 2026 (SHA-256 starts f213bf4ff7dd). It is a different file from the earlier copy behind our other UD-IQ2_S rows (7897d2c5a5ce), so it has its own row and no Lucy comparison. On the 16 GB Mac mini the earlier copy scored 78.4. The two scores are inside the tie line.
- Qwen4 35B A3B (2-bit, IQ2_XXS) on the gaming laptop is the December 7 version, which Unsloth replaced on December 28. It failed all three video cuts (0, 2 and 0 of 15 checks). It is a 23.4 GB file on a laptop with an 8 GB card, and ran with `--load-mode mmap --lazy-mode on`.
- Nemotron 3.5 Bolt E4B (December 4 file) on the office PC is the same file as in the 64 GB Mac mini row (77.9). The Lucy's Nemotron row is a different file.
- One of Gemma 4 26B A4B's budget trackers on the 32 GB Mac mini opened as a blank page, because the model closed its style block with the wrong tag. It passed 1 of 47 checks.
- The 28 animated title pages from these tests were marked again under the corrected checks and lost no marks. The other two title runs, both by Qwen3 8B on the office PC, ran out of time and have no page. Page files were not kept, so we rebuilt each page from the model's saved reply.
- The tie line and groups come from the Lucy rows only, so they do not change.

Eleven folders in `evidence/` have the count of checks passed and the timing for all 27 runs of each new setup and of the repeat, the speed of every finished reply, the memory samples and the setup. As with the rest of this dataset, they leave out the checks and the models' answers.

## Earlier December 30 update (r1): six more home-machine results

This edition adds six setups (162 runs), tested from December 24 to 30, 2026 UTC. Each test ran every job three times, and the machine that ran the model also ran the checks. No earlier score, group or timing changed.

| Model | Machine | Score | Same file on the Lucy | Tokens a second | Average wait per job | Replies cut off | Engine version |
|---|---|---:|---:|---:|---:|---:|---|
| Glimmer 1.5 30B (3-bit) | Mac mini (32 GB) | 99.3 | 99.8 | 13.1 | 14.6 min | 0 of 42 | llama.cpp b13633 |
| Inkling 2 Mini | Mac mini (32 GB) | 98.8 | 98.7 | 12.7 | 28.6 min | 5 of 47 | llama.cpp b12611 |
| LFM2.5 24B A2B | Mac mini (32 GB) | 76.6 | 75.6 | 73.5 | 3.7 min | 9 of 62 | llama.cpp build 11538 |
| Qwen3.6 35B A3B (Unsloth) | Mac mini (64 GB) | 90.7 | not tested there | 70.6 | 3.0 min | 0 of 52 | llama.cpp b13633 |
| Ternary Bonsai 2.5 27B | Mac mini (64 GB) | 90.2 | 86.7 | 24.7 | 20.5 min | 11 of 54 | llama.cpp b12611 |
| Gemma 4 31B (Unsloth) | Gaming laptop | 93.8 | not tested there | 4.1 | 7.4 min | 0 of 114 | llama.cpp b12199 |

- The four files that also ran on the Lucy scored inside the 10.0-point tie line of their Lucy score.
- Gemma 4 31B (Unsloth) is Unsloth's 18.3 GB Q4_K_M file (SHA-256 starts 38bd64c852c4), with thinking off. It is not the 18.7 GB LM Studio file behind the other two Gemma 4 31B rows, so its score has no Lucy comparison. It is bigger than the laptop's 8 GB card, so part of it ran from system RAM. The laptop's free memory fell as low as 162 MB during the test, so its speed may be lower than on a PC with more memory.
- Qwen3.6 35B A3B (Unsloth) is the same file as in the gaming laptop row (92.3). The Lucy's Qwen3.6 row is a different file.
- Two runs gave no answer and scored 0 of 15: the third video cut for LFM2.5 24B A2B and for Ternary Bonsai 2.5 27B. All three tries in each hit the reply limit. Two of LFM2.5's Bean Catch games were cut off part-way through the file and passed 4 of 28 checks each. In Ternary Bonsai 2.5 27B's first budget tracker the checks stopped after 30 of 47; the ones not reached count as not passed.
- The 18 animated title pages from these tests were marked again under the corrected checks and lost no marks. Page files were not kept, so we rebuilt each page from the model's saved reply.
- The 32 GB Mac mini's own checker was still the version before the December 23 budget tracker correction. It gave Glimmer 1.5 30B (3-bit)'s second tracker 44 of 47, failing the three checks for a correct price shown with the date straight after it. Under the corrected checks, read from the notes it saved, that run counts 47 of 47, which moves the overall score from 99.1 to 99.3.
- The tie line and groups come from the Lucy rows only, so they do not change.

Six folders in `evidence/` have the count of checks passed and the timing for all 27 runs of each new setup, the speed of every reply, the memory samples and the setup. As with the rest of this dataset, they leave out the checks and the models' answers.

## Earlier December 29 update (r2): runs with a cut-off reply

This edition adds columns that show how many runs had a reply cut off at the length limit. No score, group, timing or other existing value changed, and there were no new model runs.

- `scores.csv` has `runs_with_cut_off_min`, `runs_with_cut_off_max` and `runs_with_cut_off_basis`. Each setup has 27 runs. A run counts if any reply in it was cut off, even if a later try finished, so this is not a count of failed runs.
- `runs.csv` has `replies_cut_off_min` and `replies_cut_off_max` for each run. The two are the same for 2,417 of the 2,538 runs.
- When the min and max are the same, the number is exact. That is true for 83 of the 94 setups.
- For 50 setups we counted the runs in the saved log of every reply. Another 13 had no cut-off replies, and 9 had exactly one.
- For the other 22 we did not have the full log to hand, so we worked the number out from the published totals, plus saved logs of single runs for one setup. A cut-off reply uses exactly the length limit in tokens, and a finished reply uses fewer. This held for all 270 cut-off and 2,622 finished replies in the logs we checked. With each run's `output_tokens` and `tries`, and the setup's `replies` and `replies_cut_off`, 10 setups have only one possible answer. One more, Qwen3.8 27B (2-bit) on the Lucy, has 11 to 13 from the totals. Saved logs of 15 of its runs, matched on tokens, tries and time, settle it at 13. The other 11 have a range. The same kind of logs also narrowed three of the per-run counts for Qwen3 4B on the Lucy.
- We tried the same method on the 50 setups with full logs. It was never wrong. Of the 29 with two or more cut-off replies, it gave the exact number for 12 and a range that included it for 17. The other 21 had one or none, where the answer is automatic.
- The length limit is not the same for every setup, so compare these numbers only between setups with the same `reply_length_limit_tokens`.

## Earlier December 29 update (r1): Unsloth's December 28 Qwen4 2-bit file on the 24 GB Mac mini

This edition adds one setup (27 runs), tested on December 29, 2026 UTC on the 24 GB Mac mini: the version of Unsloth's Qwen4 35B A3B UD-IQ2_XXS file that Unsloth put up on December 28, 2026. It has the same file name as the version behind our two earlier IQ2_XXS rows, but a different fingerprint. The earlier rows stay as they were. No earlier score, group or timing changed.

| File on the 24 GB Mac mini | First part, SHA-256 (first 12) | Score | Tokens a second | Average wait per job | Replies cut off | Output tokens, 27 runs |
|---|---|---:|---:|---:|---:|---:|
| December 7 version (tested December 25) | a3279790ac5e | 96.5 | 47.9 | 5.9 min | 3 of 43 | 452,293 |
| December 28 version (tested December 29) | ec9685f94d5e | 91.6 | 46.1 | 9.4 min | 12 of 53 | 695,420 |

- The two scores are inside the 10.0-point tie line, so we call them tied. This is one test of each file on one machine.
- Both tests used llama.cpp release b13633, the same options, sampling settings, jobs and checks. The second part of the file is the same in both versions.
- The new version wrote 54% more output tokens, thinking included, and its writing time was 60% longer.
- Two runs cost it the most: one video cut (0 of 15 checks: all three of its tries hit the 32,768-token limit with no answer) and one Bean Catch game (4 of 28: the reply hit the limit part-way through the file). It scored higher than the earlier version on the spreadsheet chart (97.7 against 89.7) and the animated title (96.5 against 87.7).
- At least 28% of the Mac's memory stayed free. The Mac mini marked its own runs, and the three animated title pages were marked again under the corrected checks and lost no marks.
- We have not run this version on the Lucy, so the row has no Lucy comparison and is not one of the 55 machine-and-file pairs. The tie line and groups come from the Lucy rows only, so they do not change.
- The new row's model_id is `qwen4-35b-a3b-ud-iq2xxs-dec28`. The published file is at Hugging Face revision `b068eeccbecff93347583944ec4d42bca763b8ce`.

One folder in `evidence/` has the count of checks passed and the timing for all 27 runs, the speed of every reply, the memory samples and the setup. As with the rest of this dataset, it leaves out the checks and the model's answers.

## Earlier December 27 update (r2): animated title marking corrected, and a new laptop result

Our animated title checks read the text a page asks the browser to draw, not the picture it makes. So a page could earn marks for a title, subtitle or countdown that nobody could see, such as black text on a black background. The checks now also look at the picture, every half second: the title from second 2 to second 8, the subtitle from 4 to 9 and the countdown from 2 to 8 (the countdown at two more moments as well, just before second 4 and at second 6.25, where the earlier checks already read it; no result depends on those two). A text counts as seen at one of those moments when at least a tenth of its letter area shows in the picture and its type is at least 22 pixels tall. A title, subtitle or countdown that can be seen at fewer than half of the moments where the page draws it earns none of its marks. One that cannot be seen at two half-second checks in a row loses the mark for being shown. That covers the eight checks on the title, subtitle and countdown; the other eleven checks are unchanged.

We drew the saved animated title answers behind this download's job set 0.3 results again on a MacBook Pro (Chrome 159), with no new model calls: 357 of them, which is all 354 animated title runs that were already in `runs.csv` and `cloud_runs.csv` (not the three in the new laptop row below) except six that have no saved page and already had 0 marks, plus the nine repeat runs. For 80 of the 357 (71 published runs and the nine repeat runs) the page file itself was not kept, so we rebuilt the page from the model's saved reply; on all 71 of those published runs the checks as they were before this correction gave the same 19 results on the rebuilt page as the test machine had recorded. Six of the nine repeat runs matched in the same way; the other three differed on checks of darkness, movement or drawing speed, never on a text check. One of those three is the repeat run that lost five marks (below): the test machine's own record of it shows a black picture that never changed. The 84 animated title runs in `job-set-0.2/`, marked out of 16 by the earlier marker, were not drawn again. Eighteen home or rented runs lost 90 marks between them, and no run gained any. No cloud run changed. A mark was removed only under the two rules above. At the moments that counted against a text, nothing of it showed, or at most about 1% of it showed, or it was drawn in type about 10 pixels tall. In three of the runs that text could be seen at other judged moments: one countdown was missing at the first three checks (seconds 2 to 3), one countdown was missing for about the first half of the seconds judged, and one subtitle showed only at its last two checks. Every other animated title mark stays as the test machine first recorded it. Fifteen nine-job scores change, by 0.2 to 2.7 points:

| Model | Machine | Score before | Score after | Animated title before | Animated title after | Marks removed |
|---|---|---:|---:|---:|---:|---:|
| Qwen3 4B | Rented RTX 5080 | 52.5 | 49.8 | 80.7 | 56.1 | 14 |
| Qwen3 8B | Lucy AI Studio | 71.8 | 69.4 | 84.2 | 63.2 | 12 |
| gpt-oss-20b | Mac mini (32 GB) | 95.2 | 93.6 | 93.0 | 78.9 | 8 |
| Flint v1.1 40B A2.5B | Mac mini (64 GB) | 91.3 | 89.7 | 96.5 | 82.5 | 8 |
| Qwen3 4B | Mac mini (24 GB) | 58.0 | 56.5 | 77.2 | 63.2 | 8 |
| Qwen3 4B | Office PC | 30.7 | 29.2 | 52.6 | 38.6 | 8 |
| Nemotron 3.5 Bolt E4B (December 4 file) | Mac mini (64 GB) | 79.3 | 77.9 | 80.7 | 68.4 | 7 |
| LFM2.5 24B A2B | Mac mini (64 GB) | 65.9 | 64.6 | 93.0 | 80.7 | 7 |
| Qwen3 8B | Mac mini (24 GB) | 67.4 | 66.1 | 84.2 | 71.9 | 7 |
| Qwen3 8B | Gaming laptop | 62.8 | 62.0 | 82.5 | 75.4 | 4 |
| LFM2.5 24B A2B | Lucy AI Studio | 76.0 | 75.6 | 94.7 | 91.2 | 2 |
| Gemma 4 31B | Mac mini (64 GB) | 97.6 | 97.2 | 94.7 | 91.2 | 2 |
| Nemotron 3.5 Bolt E4B | Lucy AI Studio | 72.7 | 72.5 | 84.2 | 82.5 | 1 |
| Nemotron 3.5 Bolt E4B | Rented RTX 4070 Ti | 74.2 | 74.0 | 78.9 | 77.2 | 1 |
| Qwen3 4B | Gaming laptop | 56.2 | 56.0 | 75.4 | 73.7 | 1 |

The tie rule is unchanged, but it is calculated from every Lucy file, so the tie line moves from 10.16 to 10.01 points, shown as 10.0 (it was 10.2); the pooled standard deviation is now 5.0 points. No Lucy file changed group, and no file changed place among the files on its own machine. Thirteen files were tested on three or more machines. Comparing each with the same file on the Lucy gives 54 machine-and-file pairs before the new laptop row below: 49 are inside the tie line, the same count as before, but LFM2.5 24B A2B on the Mac mini (24 GB) moved inside it and LFM2.5 24B A2B on the Mac mini (64 GB) moved outside it.

Between two files on the same machine, six pairs changed sides of the tie line, because the line is smaller or a score moved. Now inside it: gpt-oss-20b and Qwen3.8 27B (2-bit) on the Mac mini (32 GB) (11.51 points apart before, 9.95 now). Now outside it: Ternary Bonsai 2.5 27B and Qwen3.8 27B (2-bit) on the Lucy AI Studio (10.09 points apart before, 10.09 now); Gemma 4 26B A4B and gpt-oss-120b on the Lucy AI Studio (10.05 points apart before, 10.05 now); LFM2.5 24B A2B and Qwen3.6 35B A3B on the Lucy AI Studio (9.74 points apart before, 10.13 now); gpt-oss-20b and Qwen3.8 27B (2-bit) on the Mac mini (24 GB) (10.06 points apart before, 10.06 now); gpt-oss-20b and Qwen4 35B A3B (4-bit, IQ4_XS) on the rented RTX 4090 (10.04 points apart before, 10.04 now). None of these changed a Lucy group. Pairs across two machines other than against the same file on the Lucy, pairs of cloud models, and pairs of a cloud model with a home file are not listed here.

`jobs.csv` has the recalculated gap and swing for the animated title (36.8 and 10.8; they were 36.8 and 9.8).

The page's Kingy Verified rule gives a verdict per job (Verified: all three runs passed at least 90% of the checks; With limits: at least two of three passed 70%; Not yet: anything less). Applied to each file, four verdicts on the animated title change: LFM2.5 24B A2B on the Lucy AI Studio from Verified to With limits; Qwen3 8B on the Lucy AI Studio, Qwen3 4B on the Mac mini (24 GB) and Qwen3 4B on the rented RTX 5080 from With limits to Not yet. No cell of the page's Kingy Verified table changes, because each cell is the best verdict any file reached on that machine, and its "One model for everything" row stays the same.

The three repeat tests of Qwen3.8 27B (2-bit) in `evidence/` are not rows in `scores.csv`. Their nine animated title pages were drawn again too, and one run in the Mac mini (16 GB) repeat lost five marks, for a title, subtitle and countdown that could not be seen, so that repeat's score is 78.5, not 79.5 (the published score there is 78.4). The other repeats did not change. Each repeat's `setup.json` has its score, and the table in the earlier note below shows the scores as first marked.

The cut-offs are our own judgement. A text counts as seen when at least a tenth of its letter area shows. At the judged moments no text on any of the pages shows between 1.3% and 13% of its letter area, so any cut-off from 2% to 12% removes the same marks. Text that is partly off the picture or partly covered, but still shows at least a tenth, keeps its mark for being shown: where a text sits is still judged by the placement checks, and the way they judge it is unchanged. With a cut-off of half the letter area in place of a tenth, ten more runs would each lose one mark: five where 13% to 29% of the subtitle is on the picture, and five where the top of the countdown is off the picture, so that for one second only 43% to 48% of the number 7 shows. In all ten the test machine had already taken away the placement mark. Text that cannot be seen at one check only keeps its marks: it takes two half-second checks in a row, so text hidden for just under a second can keep them. The countdown is judged by the picture from second 2 to second 8 only, because the brief lets it fade with everything else at the very start and end. Without those two allowances (every moment checked, and the countdown from second 1 to second 9), eight more published runs and one more repeat run would each lose one mark. Any smallest type size from 11 to 40 pixels gives the same result as 22. One comparison depends on these choices. LFM2.5 24B A2B on the 24 GB Mac mini is inside the tie line of the same file on the Lucy by 0.02 points. With some of the stricter choices we tried (a letter-area cut-off of 45%, half, 60% or 75%, or both allowances removed), the tie line would be a little smaller and that pair would be just outside it. We tried no cut-off above 75%. Under every choice we tried, the Lucy's groups, the order on each machine, every other comparison of a file with the same file on the Lucy and every other pair of files on one machine come out as they do in this edition. Pairs of different files on different machines were not compared. The checks measure whether the text shows, not whether it is easy to read: faint text, text drawn over other text, text that is mostly covered and text in colours close to the background can still earn marks. Text is looked at every half second, so something that hides it between two of those moments is not seen by the checks. Each page that lost a mark was marked twice on the same MacBook Pro with the same corrected checks, and the two markings had to agree.

The December 4 laptop pair keeps its own label and rules; its six animated title pages were drawn again too and none of them lost a mark. Notes on earlier editions below show scores, tie lines and gaps as they were first published. The table above lists every score this correction changed.

In `runs.csv` the changed runs have a lower `checks_passed` and `run_score`; in `evidence/`, `counted_passed` is lower and `raw_passed` keeps the first count. Rows marked under the main rules now carry grading edition `2026-12-27` (it was `2026-12-23`): home, rented and cloud rows, although no cloud score changed. The checks and the models' answers are not in this dataset.

### New result: Qwen3.8 27B (2-bit) on the gaming laptop

This edition also adds one setup (27 runs), tested from December 25 to 27, 2026 UTC. The laptop marked its own runs. Its three animated title pages were marked again under the corrected checks and lost no marks.

| Model | Machine | Score | Same file on the Lucy | Tokens a second | Average wait per job | Replies cut off | Engine |
|---|---|---:|---:|---:|---:|---:|---|
| Qwen3.8 27B (2-bit) | Gaming laptop | 86.6 | 96.8 | 6.9 | 84 min | 17 of 57 | llama.cpp build 11538 |

- The gap from the Lucy is 10.17 points before rounding, just outside the 10.01-point tie line. In the December repeat (see the r4 note below) the Lucy itself scored 84.9 with this file, so part of the gap may be the file's own swing.
- With this row there are 55 machine-and-file pairs: 49 are inside the tie line and six are outside it. The tie line and the Lucy groups come from the Lucy rows only, so this row does not change them.
- The Bean Catch game (4, 27 and 4 of 28 checks) and the video cut (14, 0 and 15 of 15) cost it the most marks.
- No reply hit our 90-minute limit, but the longest took 89 minutes.
- This was the laptop's second full test of this file. The first, from December 5 to 7, 2026 UTC, scored 64.9: in 8 of its 27 runs one reply took more than 90 minutes, and the run stopped there. It used llama.cpp b12199 (from the launch script), and the Lucy marked it. We ran the test again on build 11538, the build the other machines used for this file, and that second test is the row here. A reply that fills the 32,768-token limit takes this laptop close to 90 minutes (the 17 in the second test took 84 to 89), so a small slowdown is enough to hit the limit. That is the likely reason the first test lost so many runs; we have not proved it. On December 7 we ran six of the first test's runs again, one of them twice. Of those seven tries, two passed every check and three hit the limit, one of them because it had waited about 82 minutes behind another run. Two more attempts in the first test failed on December 6 because the connection dropped; we set them aside and ran them again. The first test and the seven tries count towards no score; the seven tries are shown as first marked. Their check counts and timings are in `evidence/qwen3.8-27b-iq2s-laptop-first-test-2026-12-07/`.

## Earlier December 27 update (r1): cloud thinking column corrected

This edition changes no score, cost, run or timing. It corrects one column of `cloud.csv` and adds a note to another.

- `thinking` now says `on (requested)` for all 26 cloud models. Editions up to `v2-js0.3-2026-12-26-r4` said `maker default`, and the field list said "always the maker's default". That was wrong: every request asked for thinking to be on and set no effort level. Not every reply shows thinking; [the record of the thinking setting (ZIP)](https://kingy.ai/wp-content/uploads/kingy-tests/kingy-scoreboard-cloud-thinking-394dbe626e87/Kingy-Scoreboard-cloud-thinking.zip) has the count for each model. [Correction](https://kingy.ai/corrections/#local-ai-scoreboard-cloud-thinking-2026-12-26).
- `reply_length_limit_tokens` is still 32768 for every cloud model. Its note now says that this is the limit our requests set, and that Grok 4.7's replies were not stopped at it: 17 of its 41 replies wrote more, thinking included. [Correction](https://kingy.ai/corrections/#local-ai-scoreboard-reply-limit-2026-12-26).

The same 26 values changed in the `cloud` list of `scoreboard.json`. Rows for home machines and rented cards, `cloud_runs.csv` and `cloud_providers.csv` are unchanged. Seven home and rented rows (Inkling 2 Mini and Ternary Bonsai 2.5 27B) also say `maker default`; this correction does not cover them. The archived December 7 files in `editions/` are unchanged and still say `maker default`. Under "Method and limits", the line about maker settings now says it means the home and rented rows.

## Earlier December 26 update (r4): three more 64 GB Mac mini results, three repeats and a note on Qwen3.8 27B files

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

Unsloth replaced five of the six Qwen3.8 27B files we tested on its Hugging Face page (unsloth/Qwen3.8-27B-GGUF) on November 11 and 12, 2026 UTC. All our Qwen3.8 27B tests started after that, but used earlier copies of those five files. When this note was written we had not tested the current ones. We have since tested one, the November 11 UD-IQ2_S file, on the 16 GB Mac mini (see the December 31 update). The 8-bit file has not changed. Checked December 26, 2026.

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

## Earlier December 26 update (r3): a 6-bit Qwen3.8 27B and the first office PC result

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

## Earlier December 26 update (r2): Qwen3.8 27B 2-bit on the 32 GB Mac mini

This edition adds one setup (27 runs), tested from December 25 to 26, 2026 UTC. The Mac mini ran the model and the checks, with the same check files (same job fingerprints) as most earlier rows.

| Model | Machine | Score | Same file on the Lucy | Tokens a second | Average wait per job | Replies cut off | Engine version |
|---|---|---:|---:|---:|---:|---:|---|
| Qwen3.8 27B (2-bit) | Mac mini (32 GB) | 83.7 | 96.8 | 12.5 | 54.8 min | 19 of 66 | llama.cpp build 11538 |

The score is outside the tie line (10.2 points) of the same file on the Lucy. The same file also scored below that line on the 16 GB and 24 GB Mac minis (78.4 and 81.2). We do not know why.

An earlier run of this file on the same Mac, on December 12 and 13, 2026, is not in this dataset. One of its 27 tries lost its connection to the model, so it has no full score. Counting that try as zero gives 91.7, and counting it as full marks gives 95.4. Both runs are in the results file linked from https://kingy.ai/blog/best-local-ai-models-32gb/.

Three tries in this run ended with no answer and scored zero: two animated titles and one budget tracker.

The tie line, the Lucy groups and every earlier score and timing are unchanged. The tie line is calculated from Lucy files, and the new row is not on the Lucy.

One folder in `evidence/` has the count of checks passed and the timing for all 27 runs, the speed of every reply, the memory samples and the setup. As with the rest of this dataset, it leaves out the checks and the model's answers.

## Earlier December 26 update (r1): five more home-machine results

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

## Earlier December 25 update (r1): Hy4.1 Flash on the Lucy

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

## Earlier December 24 update (r5): five more home-machine results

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

## Earlier December 24 update (r4): Glimmer 1.5 30B on a rented 24 GB graphics card

This edition adds two setups (54 runs): the 3-bit and 4-bit files of Glimmer 1.5 30B on an NVIDIA GeForce RTX 4090 (24 GB), rented by the hour from RunPod's secure cloud. Both ran on December 24, 2026 UTC. The model files (same SHA-256), jobs, checks, context, reply limit, sampling settings and llama.cpp release (b13633) are the same as in the Lucy rows. The card used a build for NVIDIA with 8 processor threads. The rented machine only ran the model; the checks ran on the Lucy.

| Model file | Score, RTX 4090 | Score, Lucy | Tokens a second, RTX 4090 | Tokens a second, Lucy | Average wait per job, RTX 4090 | Average wait per job, Lucy | Replies cut off, RTX 4090 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Glimmer 1.5 30B (3-bit), 12.6 GB | 99.1 | 99.8 | 71.8 | 18.6 | 3.0 min | 10.9 min | 0 of 44 |
| Glimmer 1.5 30B (4-bit), 15.7 GB | 99.8 | 99.3 | 53.2 | 14.0 | 4.4 min | 16.1 min | 0 of 46 |

All four scores are inside the 10.0-point tie line, so we do not rank them. What changed is speed. Peak card memory, from nvidia-smi samples about every 10 seconds, was 10.9 GiB for the 3-bit file and 15.3 GiB for the 4-bit file.

The folders `evidence/glimmer1.5-30b-ista-iq3xxs-rtx4090-2026-12-24` and `evidence/glimmer1.5-30b-meta-q4k-rtx4090-2026-12-24` have the count of checks passed and the timing for all 27 runs of each file (reply_seconds is waiting for replies; attempt_seconds is the whole attempt, without grading), the speed of every reply, the card memory samples and the setup. As with the rest of this dataset, they leave out the checks and the models' answers.

This edition also corrects two summary fields in `scoreboard.json`: edition r3 still gave the tie line there as 10.5 points and the pooled standard deviation as 5.2. The right values, already used everywhere else in r3, are 10.0 and 5.0. No earlier score, group or timing changed.

## Earlier December 24 update (r3): Flint 40B A2.5B re-tested on the Lucy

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

## Earlier December 24 update (r2): eight new results and a marking correction

The scores and the tie line in this note and the older ones below are as first published.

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

## Earlier December 23 additions

The scores in these three notes are as first published. The table above lists the ones the budget tracker correction changed.

### December 23 results on a 64 GB Mac mini

The December 24 r1 edition added a tenth machine: a Mac mini with Apple's M5 Pro chip and 64 GB of shared memory. Five model files ran all nine jobs three times, which is 135 more runs. Four finished on December 23, 2026 UTC. Glimmer 1.5 finished early on December 24 UTC.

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

At that release, all earlier rows, the tie line (10.5 points) and the Lucy groups were unchanged.

### December 23 Glimmer 1.5 results on two Mac minis

The December 23 r3 edition added ISTA-DASLab's 12.6 GB IQ3_XXS file of Glimmer 1.5 30B on the 16 GB and 24 GB M6 Mac minis. It is the same file as on the Lucy, on the same llama.cpp release (b13633), with the same settings. That is 54 more runs, all measured on December 23, 2026 UTC. Both setups score 99.3, against 99.5 on the Lucy. No reply was cut off.

The checks for these two setups ran on each Mac mini. For the earlier Mac mini setups they ran on the Lucy. The check files are the same (same job fingerprints).

gpt-oss-20b failed to fit on the 16 GB Mac mini on an older llama.cpp build (11538). It has not been tried again there on b13633, so the two results do not compare the files alone.

At that release, all earlier rows, the tie line (10.5 points) and the Lucy groups were unchanged.

### December 23 Glimmer 1.5 results on the Lucy

Two new setups on the Lucy AI Studio: Meta's Glimmer 1.5 30B as ISTA-DASLab's 12.6 GB IQ3_XXS file and as Meta's own 15.7 GB INT4 Q4_K file. They add 54 runs, all measured on December 23, 2026 UTC on llama.cpp release b13633, with extra-high (xhigh) reasoning requested, Meta's default. The scores are 99.5 and 99.3.

The tie rule is unchanged, but it is calculated from every Lucy file. With 19 files instead of 17, the tie line moves from 11.1 to 10.5 points. gpt-oss-20b on the Lucy moves from the top group to Group 2. Its score is still 88.1, but Glimmer raised the top score, which leaves it 11.5 points behind, outside both the old line and the new one. No other score or group changed. `jobs.csv` has the recalculated gaps and swings.

## Context and reproducibility

[Settings](settings.csv) covers all 110 local and rented setups. [Evidence by attempt](attempt-settings.csv) distinguishes 2,816 server-log matches from 154 dated launch records. The window and reply cap are different settings. See the [data dictionary](SETTINGS.md) for reasoning, sampling, seeds, runtime flags and missing information. Both tables are in settings.json and scoreboard.json. All earlier timings are unchanged.

## MacBook Pro reply counts

On the M4 Pro MacBook Pro, Kingy recorded 107 gpt-oss-20b requests. One failed before returning a reply. One of the 106 timed replies reached the 16,384-token limit. Generation averaged 70.1 tokens per second. The score remains 89.5.

The original `replies` field retains 107 for compatibility. For this row, divide `replies_cut_off` by `completed_replies`. The four new fields in `scores.csv` and `scoreboard.json` are `requests`, `completed_replies`, `timed_replies` and `failed_requests`. A completed reply includes a response that reached the token limit. Blank CSV cells and JSON nulls mean we have not verified that breakdown for the row. They do not mean zero.

Kingy measured these results from November 14 to December 31, 2026 UTC. The rows from before December 23 use the December 14 Scoreboard snapshot. Cite Kingy AI, Kingy Local AI Scoreboard, the edition and the source link.

## December 22 run times

`runs.csv` and its JSON equivalent now include `reply_seconds`, `output_tokens` and `tries` for all 1,512 local and rented runs. They come from the saved logs of the same runs. No scores, checks, engine versions or summary figures changed, and there were no new model calls. Cloud runs do not have these fields.

To get the average wait per job shown on the [Scoreboard](https://kingy.ai/local-ai-scoreboard/), average `reply_seconds` over a configuration's 27 runs and divide by 60. For the two Qwen3 rows on the office PC, first add 5,400 seconds for each run marked in `failure_note`; the result is a minimum. Times depend on the machine and the engine version, so check both before comparing. The December 4 pair used separate settings, so keep its times apart too.

In four gpt-oss-20b file-search runs (`job_id` `tools`: run 1 on the MacBook Pro and all three on the rented RTX 4090), the model server stopped with an error partway because it could not read a tool call the model wrote. These runs count in the scores as they ended. Their time and tokens cover only the replies before the error, so they look shorter than a full run.

If the connection to the model dropped, our test program sent the same request again. Only the attempt that got a reply is timed. Runs that were set aside and run again are not included.

## December 20 file-search correction

The grader now accepts a labelled service total following the week range and a zero-padded opening time with the correct effective date. The search task still has 17 counted checks. We checked the saved results of all 240 file searches in the December 11 group. Two run scores change, both for gpt-oss-20b MXFP4 on the 24 GB M6 Mac mini (Thinking · Medium requested). Runs 1 and 3 rise from 14 to 15 and 15 to 16 out of 17. The job rises from 90.2 to 94.1 and the nine-job score from 90.6 to 91.0. The folder contained 38 files. The separate December 4 laptop comparison retains its original rules and scores. No new generation, timing change or change to the tie line.

That grading date identified the common rules used to review the 80 configurations. Existing measurement dates stay intact. The December 20 release followed v2-js0.3-2026-12-18-r1.

## December 18 engine versions

The `scores.csv` and `runs.csv` files and their JSON equivalents now include `engine_name`, `engine_version` and `engine_source`. The December 18 edition preserved December 16 scores, rules and measurements.

Each historical run inherits the version recorded for its test setup. Five gaming laptop setups rely on launch scripts. A versioned path identifies the intended build but cannot prove which binary ran on every trial. Compare the engine name and version alongside the model file and hardware. If versions differ, hardware alone may not explain a gap.

| Source | How Kingy identified the version |
|---|---|
|`server_record`|Saved server configuration or versioned executable path|
|`server_path_audit`|Server path matched to the historical build audit|
|`version_log`|Version log matched to the model test|
|`launch_script`|Version in the launch script only|
|`test_receipt`|Recorded runner in the December 4 laptop test|

## Earlier grading correction

The [December 11 correction](https://kingy.ai/corrections/#local-ai-scoreboard-rescore-2026-12-11) removed two checks that the instructions did not ask for. The landing page now has 16 checks instead of 17. File search has 17 instead of 18. Kingy used the saved work and made no new model calls for this correction.

Compared with December 7, 70 of 73 previously listed scores changed at one decimal place. Three stayed the same. Nine more configurations are included. See [release notes](RELEASE.md) and the [December 7 files](editions/2026-12-07.zip).

## Which rows to compare

| Grading edition | Scope | Scores | Runs |
|---|---|---:|---:|
| 2026-12-27 | Lucy, four rented cards, four Mac minis, fourteen gaming laptop configurations, two MacBook Pro configurations and three office PC configurations | 108 | 2,916 |
| 2026-12-27 | Cloud models | 26 | 702 |
| 2026-12-04 | [Qwen4 vs MiniCPM5 on the gaming laptop](https://kingy.ai/blog/minicpm5-vs-qwen4-8gb-vram/) | 2 | 54 |

Keep the December 4 pair separate. Both used the original 17 landing page and 18 file search checks, a 32,768-token context, 4,096 tokens per reply and thinking off. The 85.0 and 60.4 scores describe this head-to-head. It has its own elapsed time measure.

## Lucy AI Studio, 128 GB

Cephalon sent us the Lucy AI Studio for free and paid for an earlier video on the Kingy AI YouTube channel. They did not pay for this scoreboard, do not see results before they are published, and have no say in them. Kingy AI bought the Mac, the laptop, the office PC and the four Mac minis. Kingy AI also rents the RTX 4070 Ti, RTX 5080, RTX 4090 and RTX 5090 by the hour from RunPod and pays for them itself. Claude, an AI made by Anthropic, runs the tests. Kingy AI also pays for the cloud runs itself, through OpenRouter. 5 of the 26 cloud models we compare (Claude Opus 5.5, Claude Sonnet 5.5, Claude Fable 5.1, Claude Haiku 5.5 and Claude Fable 5.2) are made by Anthropic, the company behind Claude; they get the same jobs and the same code checks as every other model, and Anthropic has no say in the results. Scores come from fixed code checks, and Kingy AI's editor picks the best creative results without knowing which model made them.

| Model | Score | Group | Model file | Writing time | Tokens a second | Engine version |
|---|---:|---|---|---:|---:|---|
| Glimmer 1.5 30B (3-bit) | 99.8 | Top group (tied) | IQ3_XXS (3-bit, ISTA-DASLab), 12.6 GB | 4.9 h | 18.6 | llama.cpp b13633 |
| Glimmer 1.5 30B (4-bit) | 99.3 | Top group (tied) | INT4 Q4_K (4-bit, Meta), 15.7 GB | 7.3 h | 14.0 | llama.cpp b13633 |
| Inkling 2 Mini | 98.7 | Top group (tied) | UD-Q4_K_M (4-bit), 16.6 GB | 8.1 h | 19.2 | llama.cpp b12611 |
| gpt-oss-120b | 97.4 | Top group (tied) | MXFP4 experts (file named F16), 65.4 GB | 1.0 h | 33.8 | llama.cpp build 11538 |
| Qwen3.8 27B (2-bit) | 96.8 | Top group (tied) | UD-IQ2_S (2-bit), 8.4 GB | 13.8 h | 18.8 | llama.cpp build 11538 |
| Hy4.1 Flash | 96.2 | Top group (tied) | IQ4_XS (4-bit, Xylolabs), 122.6 GB | 14.3 h | 15.2 | llama.cpp b13681 |
| Mistral 5 Nano | 96.0 | Top group (tied) | MXFP4, 53.4 GB | 5.6 h | 31.5 | llama.cpp b13633 |
| Qwen4 35B A3B | 95.3 | Top group (tied) | UD-Q4_K_M (4-bit), 35.2 GB | 3.2 h | 45.4 | llama.cpp commit 74e7f44 |
| Flint 40B A2.5B | 94.5 | Top group (tied) | Q4_K_M (4-bit), 23.4 GB | 2.3 h | 62.4 | llama.cpp b13633 |
| Qwen4 35B A3B (2-bit, IQ2_XXS) | 94.1 | Top group (tied) | UD-IQ2_XXS (2-bit), 23.4 GB | 2.6 h | 63.0 | llama.cpp b13633 |
| Gemma 4 31B | 92.5 | Top group (tied) | Q4_K_M (4-bit), 18.7 GB | 1.3 h | 10.5 | llama.cpp build 11538 |
| Flint v1.1 40B A2.5B | 92.3 | Top group (tied) | Q4_K_M (4-bit), 23.4 GB | 2.8 h | 61.8 | llama.cpp b13633 |
| Qwen3.8 27B (3-bit) | 91.7 | Top group (tied) | UD-Q3_K_XL (3-bit), 13.1 GB | 18.2 h | 14.2 | llama.cpp build 11538 |
| gpt-oss-20b | 88.3 | Group 2 | MXFP4, 12.1 GB | 0.7 h | 60.1 | llama.cpp build 11538 |
| Gemma 4 26B A4B | 87.4 | Group 2 | Q4_K_M (4-bit), 16.8 GB | 0.7 h | 51.8 | llama.cpp build 11538 |
| Qwen3.8 27B (4-bit) | 87.2 | Group 2 | UD-Q4_K_M (4-bit), 16.5 GB | 25.7 h | 12.1 | llama.cpp build 11538 |
| Ternary Bonsai 2.5 27B | 86.7 | Group 2 | Q2_0 (ternary), 7.7 GB | 11.8 h | 20.9 | llama.cpp b12611 |
| Qwen3.8 27B (5-bit) | 86.2 | Group 2 | UD-Q5_K_M (5-bit), 19.8 GB | 27.8 h | 10.3 | llama.cpp build 11538 |
| Qwen3.6 35B A3B | 85.7 | Group 2 | Q4_K_M (4-bit, Ollama file), 21.7 GB | 1.4 h | 62.0 | llama.cpp build 11538 |
| Qwen3.8 27B (6-bit) | 83.5 | Group 2 | UD-Q6_K (6-bit), 22.0 GB | 29.7 h | 9.4 | llama.cpp build 11538 |
| LFM2.5 24B A2B | 75.6 | Group 3 | Q4_K_M (4-bit), 14.5 GB | 1.4 h | 96.7 | llama.cpp build 11538 |
| Nemotron 3.5 Bolt E4B | 72.5 | Group 3 | Q4_K_M (4-bit), 6.2 GB | 1.1 h | 51.3 | llama.cpp build 11538 |
| Qwen3 8B | 69.4 | Group 3 | Q4_K_M (4-bit), 5.0 GB | 2.4 h | 35.8 | llama.cpp build 11538 |
| Qwen3 4B | 51.9 | Group 4 | Q4_K_M (4-bit), 2.5 GB | 1.8 h | 52.9 | llama.cpp build 11538 |

The top thirteen are tied. The tie line is 10.0 points, twice the pooled standard deviation of the three full passes on Lucy. Three runs per job give a limited estimate of variation. Small gaps can change on a repeat.

## How to reproduce the scores

For each run, divide checks_passed by checks_total and multiply by 100. Average the three exact percentages for each job, then average the nine job scores with equal weight. Round half up only at the end to one decimal. The displayed run percentages have two decimals. Averaging rounded numbers can give a different last digit.

Join local results by machine_id and model_id. Join cloud results by openrouter_id. Keep grading_edition with those keys, especially when combining releases. Job set 0.2 and Blender are separate from these scores. Hidden checks, answers and private prompts are excluded.

## Files

| File | Contents |
|---|---|
| scores.csv and runs.csv | 110 local and rented configurations and 2,970 runs |
| cloud.csv and cloud_runs.csv | 26 cloud configurations and 702 runs, with total costs in the summary |
| cloud_providers.csv | Which companies answered the cloud requests, one row per model and company |
| jobs.csv | Nine job descriptions and both sets of check counts |
| scoreboard.json | The same tables, including cloud runs, plus metadata and Blender results |
| schema.json | Field definitions and grading editions |
| eval.yaml | Task definitions for community evaluations on Lucy |
| job-set-0.2/ and blender.csv | Earlier data, preserved unchanged |
| evidence/ | Per-run counts and timings for the Flint repeat, the two RTX 4090 tests, the five home-machine tests added on December 24, Hy4.1 Flash, the eleven tests added on December 26, the three Qwen3.8 27B repeats, the gaming laptop's two Qwen3.8 27B tests, the December 28 Qwen4 2-bit file, the six tests added on December 30, and the ten tests and one repeat added on December 31 |
| MANIFEST.sha256 | SHA-256 of each other file in this edition |

## Method and limits

- A job score is the share of that job's hidden checks passed, averaged over three runs. 100 means every check passed every time.
- The score is the average of the nine job scores.
- Each model gets up to two more tries if its file shows a problem a real user would see (a script error, a crash, a failing public test, no file, a reply cut off at the length limit). In five of the jobs (landing page, Bean Catch, bug fix, long report and video cut), a file cut off partway does not by itself earn another try, for any model. Hidden check results are never shown to the model. The last try counts.
- The main board (home and rented rows) uses maker settings. The December 4 pair uses the separate settings above.
- Tie rule: two models are tied when their scores are closer than 10.0 points, twice the pooled standard deviation (5.0) of a model's three full-pass scores on the Lucy AI Studio.
- Jobs that did not change in job set 0.3 (landing page, game, bug fix, long report, video cut) carry over from the same model file's job set 0.2 runs on the same machine. For most files the find-facts job (version 0.5) comes from its own re-run on the same machine.
- Kingy publishes what each job asks for, but not the checks or the answers. They are not in this dataset either.

### Limits
- No single winner. The top thirteen are tied by the rule above, and their order could change on a re-run.
- Three runs per model per job: enough to see big gaps, not small ones.
- Marked by code only. Nothing here judges looks or taste.
- On the Lucy and the 32 GB and 64 GB Mac minis, Inkling 2 Mini ran on llama.cpp release b12611 and on the Lucy Flint ran on release b13633 (build 12458 on the 64 GB Mac mini); Ternary Bonsai 2.5 27B ran on release b12611 on the Lucy and the 16 GB, 24 GB and 64 GB Mac minis, and on release b13633 on the gaming laptop; Qwen4 35B A3B ran on llama.cpp commit 74e7f44 (December 3, 2026) on the Lucy and, built for NVIDIA, on the rented RTX 4090 and RTX 5090, and on release b13633 on the 64 GB Mac mini, and its 2-bit IQ2_XXS file on release b13633 on the Lucy, the 24 GB Mac mini and the gaming laptop; Glimmer 1.5 30B ran on release b13633 on the Lucy, all four Mac minis, the gaming laptop and the rented RTX 4090; Mistral 5 Nano ran on release b13633 on the Lucy and the 64 GB Mac mini; Hy4.1 Flash ran on release b13681 on the Lucy; Flint v1.1 ran on release b13633 on the Lucy, the 64 GB Mac mini and the gaming laptop; Inkling 2 Mini and LFM2.5 24B A2B ran on release b13633 on the gaming laptop; the Unsloth file of Qwen3.6 35B A3B ran on release b13633 on the gaming laptop and the 64 GB Mac mini; Inkling 2 Mini on the rented RTX 4090 and RTX 5090, and gpt-oss-20b and Qwen3.8 27B's 4-bit file on the RTX 4090, ran on b12823; the MacBook Pro used 12359, the gaming laptop used b12199 for the Unsloth file of Gemma 4 31B, its other five main launch scripts specify b12199, the office PC used b12611 and the separate December 4 pair used b12973. Remaining configurations used 11538. Compare speeds across builds with care.
- Qwen4 35B A3B's speed (45.4 tokens a second) was measured while the laptop test was being scored on the Lucy's processor, as the source page notes.
- Qwen4 35B A3B's three rented files (6-bit on the RTX 5090, 2-bit and 4-bit IQ4_XS on the RTX 4090) are other file sizes of the Lucy's model; all seven main-board Qwen4 scores are within the tie line, so the file sizes are not ranked. On the rented cards one part of each file (its per-layer token embeddings: 11.5 GB, or 21.8 GB in the 6-bit file) stayed in the machine's main memory, so it needs that much free system RAM besides the card. Each rented file had 9 replies cut off at the length limit, against 3 for the Lucy's 4-bit file (the Lucy's 2-bit IQ2_XXS file had 8), and the rented speeds (a build for NVIDIA with 8 processor threads) are not comparable with the Lucy's.
- The rented RTX 5080 and RTX 4070 Ti ran on RunPod's community cloud, the RTX 4090 and RTX 5090 on its secure cloud. gpt-oss-20b did not fit on the 12 GB RTX 4070 Ti or the 16 GB Mac mini, and Qwen3.8 27B's 4-bit file and Gemma 4 26B A4B did not fit on the 24 GB Mac mini (`did_not_fit` in scoreboard.json).


## Fields

### cloud.csv

- `model / maker / openrouter_id` — cloud model, its maker and the OpenRouter model id used
- `thinking` — what our requests asked for. `on (requested)` means thinking on, with no effort level set. Not every reply shows thinking: `cloud_thinking.csv` in https://kingy.ai/wp-content/uploads/kingy-tests/kingy-scoreboard-cloud-thinking-394dbe626e87/Kingy-Scoreboard-cloud-thinking.zip has the count for each model. Editions up to v2-js0.3-2026-12-26-r4 said "maker default" here, which was wrong: https://kingy.ai/corrections/#local-ai-scoreboard-cloud-thinking-2026-12-26
- `reply_length_limit_tokens` — the reply limit our requests set: 32768 for every cloud model. Grok 4.7's replies were not stopped at it (17 of its 41 replies wrote more, thinking included): https://kingy.ai/corrections/#local-ai-scoreboard-reply-limit-2026-12-26
- `score` — average of the nine job scores, as for the home rows
- `job_<id>` — job score: share of hidden checks passed, averaged over three runs
- `cost_all_27_runs_usd` — OpenRouter's own charge for all 27 runs, tool steps included
- `runs_no_file_reply_limit` — runs where the model used the whole 32,768-token reply limit thinking and returned no file (they count, as for every model)
- `grading_edition` — Date identifying the grading rules. See grading_editions. This is independent of job_set, job_version and the test date.
- `job_set / source_url` — Job set 0.3 and source Scoreboard URL.

### cloud_runs.csv

- `model / openrouter_id` — as in cloud.csv
- `job / job_id / job_version` — as in jobs.csv
- `run` — 1 to 3
- `checks_passed / checks_total / run_score` — as in runs.csv
- `grading_edition` — Date identifying the grading rules. See grading_editions. This is independent of job_set, job_version and the test date.
- `job_set` — Job set 0.3.

### cloud_providers.csv

- `model / maker / openrouter_id / score` — as in cloud.csv
- `provider` — company that answered, spelled as in OpenRouter's log for Kingy's account, read December 26, 2026. The log does not say which copy of the model the company ran
- `requests` — how many of the model's requests that company answered
- `requests_in_log` — all of the model's requests in the log
- `answered_requests_in_run_files` — requests Kingy's saved run files show as answered (Mistral Large 4 has 63 in the log and 61 saved; the other 2 were not traced)

### scores.csv

- `job_set` — always 0.3 in this file (job set 0.2 is in job-set-0.2/)
- `model` — model name as shown on the page
- `model_id` — stable Kingy id for the model file
- `maker` — company that made the model
- `machine` — machine that ran the model
- `machine_id` — stable Kingy id for the machine
- `chip` — processor or graphics card
- `memory` — memory available to the model
- `rented` — yes for rented cards, no for owned or supplied machines
- `llama_cpp_build` — Original llama.cpp identifier for compatibility. Blank for other engines.
- `compression` — quantisation of the GGUF file
- `file_size_gb` — file size in GB (1 GB = 1,000,000,000 bytes; all parts together for a model split into parts)
- `file_sha256_first12` — first 12 characters of the file SHA-256 (for a model split into parts, the first part)
- `thinking` — Thinking or reasoning setting for the specified configuration.
- `reply_length_limit_tokens` — length limit per reply
- `tested` — date range of the runs (UTC)
- `score` — THE SCORE: average of the nine job scores, 0 to 100
- `lucy_group` — tie group on the Lucy AI Studio board; empty on other machines
- `job_<id>` — job score: share of hidden checks passed, averaged over three runs (job ids are in jobs.csv)
- `writing_time_hours` — total time of the model requests that got a reply in the 27 runs, timed by our test program from sending each request to getting the full reply (includes reading the prompt and, for models running on a different machine from the test program, the connection)
- `tokens_per_second` — tokens written divided by the time spent writing them, from llama.cpp timing (reading the prompt left out); not tokens divided by writing_time_hours; job set 0.2 rows also count replies from set-aside attempts that were run again, job set 0.3 rows do not
- `replies` — Legacy count for the 27 runs. For gpt-oss-20b on the M4 Pro MacBook Pro this counts 107 requests, including one failure. Use completed_replies for the cutoff denominator where available.
- `replies_cut_off` — replies that hit the length limit before finishing
- `card_memory_peak_gib / card_memory_total_gib` — rented RTX 5080 and RTX 4070 Ti, Qwen4 35B A3B on the rented RTX 4090 and RTX 5090, and Glimmer 1.5 30B on the rented RTX 4090, only: peak graphics memory used (nvidia-smi) and the card's total
- `source_url` — the page to cite
- `hf_repo` — Hugging Face repo the exact file came from; empty when the file is not on Hugging Face (an Ollama download) or its repo could not be confirmed
- `hf_file` — path of the file in that repo (for a model split into parts, the first part; the other parts sit next to it in the same folder)
- `hf_revision` — full commit id of a repo revision that holds this exact file (matched by SHA-256); the file may since have been replaced on the repo's main branch
- `grading_edition` — Date identifying the grading rules. See grading_editions. This is independent of job_set, job_version and the test date.
- `second_file_sha256_first12` — Second GGUF part SHA-256 prefix where applicable.
- `total_run_seconds` — December 4 pair only. Total elapsed seconds over 27 trials including tools, repairs and grading. writing_time_hours is blank on these two rows.
- `engine_name` — Software running the model. Independent of the model file distributor.
- `engine_version` — Exact recorded version, build number, release tag or commit. Read as text.
- `engine_source` — Evidence for the setup. Historical runs inherit this value from their configuration. See engine_sources.
- `runs_with_cut_off_min` — fewest of the 27 runs that can have had at least one cut-off reply. A run counts even if a later try finished, so this is not a count of failed runs. Compare only setups with the same reply_length_limit_tokens
- `runs_with_cut_off_max` — most of the 27 runs that can have had at least one cut-off reply. Equal to the min where the number is exact
- `runs_with_cut_off_basis` — reply_log (counted in the saved log of every reply), no_cut_offs (replies_cut_off is 0), one_cut_off (replies_cut_off is 1), worked_out (the totals, plus saved single-run logs for one Lucy setup, allow only one answer) or range (they allow more than one). See the December 29 r2 update

### runs.csv

- `job_set / model / model_id / machine / machine_id` — as in scores.csv
- `job / job_id / job_version` — as in jobs.csv
- `run` — 1 to 3
- `checks_passed` — hidden checks passed in that run
- `checks_total` — Checks for that job and grading edition. Use this denominator for this run.
- `run_score` — checks_passed / checks_total x 100
- `grading_edition` — Date identifying the grading rules. See grading_editions. This is independent of job_set, job_version and the test date.
- `engine_name` — Software running the model. Independent of the model file distributor.
- `engine_version` — Exact recorded version, build number, release tag or commit. Read as text.
- `engine_source` — Evidence for the setup. Historical runs inherit this value from their configuration. See engine_sources.
- `reply_seconds` — seconds spent waiting for the model's replies in that run, added up over every try and tool step and timed by our test program from sending each request to getting the full reply (includes thinking, reading the prompt and, for models running on a different machine from the test program, the connection; leaves out our marking and requests that failed)
- `output_tokens` — tokens the model wrote in that run, thinking included, added up over every try and tool step
- `tries` — 1 to 3: how many times the model wrote its answer. A second or third try follows only a problem a real user would see. Always 1 for the file search (job_id tools), whose tool steps are not counted here
- `replies_cut_off_min` — fewest replies in this run that can have hit the length limit
- `replies_cut_off_max` — most replies in this run that can have hit the length limit. Equal to the min where the count is exact

### jobs.csv

- `job_set / job_id / job / group` — job id, name and kind (Build, Think, Create)
- `job_version` — Version of the task. Use grading_edition to identify the checks.
- `what_the_model_does` — the brief, in short
- `hidden_checks` — Checks retained under the December 11 rules and the December 20 and December 23 corrections.
- `counted_in_score` — all nine count on job set 0.3
- `best_to_worst_gap / normal_swing_between_runs / tells_the_lucy_files_apart` — whether the gap across the Lucy files is at least 10 points and at least twice the normal swing between a model's own runs
- `dec4_laptop_hidden_checks` — Checks for the December 4 head-to-head only.

### blender.csv

- `(unchanged)` — the separate Blender job, job set 0.2, eight models x 3 runs; never in the score. Fields as in job-set-0.2/README.md

