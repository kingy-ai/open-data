# Test settings and evidence

Local AI Scoreboard, job set 0.3. Join settings by machine_id and model_id. Add job_id and run to join an attempt. The 86 setups cover 2,322 attempts. These settings do not cover the separate cloud leaderboard or job set 0.2.

Of 86 setups, 70 used a 49,152-token window and 16 used 32,768. The smaller window applied to Qwen3 4B and 8B and the December 4 laptop pair. Across all nine jobs, 2,168 attempts matched saved server sessions. For 154 attempts we used dated launch records. The seven affected setups include Nemotron on the 16 GB Mac mini. The separate Python bug-fix test needed launch records for only six setups. Twelve setups combine jobs from different batches. We checked the selected batch for each job.

On the rented RTX 4090, 4-bit Qwen3.8 27B had eight CPU threads specified in the first 23 attempts. The last four logged five threads after a restart. Five early attempts on the 24 GB Mac mini use original result totals and earlier server logs because the later reply sequences differ. These are the three Qwen3 4B landing pages and its first tracker, plus the first Qwen3 8B landing page. The corresponding reply details are blank. Four gpt-oss file searches stopped on a tool error. The replies before the error still count.

The December 4 Qwen4 and MiniCPM5 scripts set three matching seeds for each job. The chart begins at 34100, the bug fix at 34200 and file search at 34900. No fixed seed was recovered for the other 84 setups. The pair used both system and graphics memory.

The eleven Glimmer 1.5 setups requested extra-high reasoning (reasoning_effort xhigh), the default on Meta's model card. Eight have short local names in model_file; the 32 GB and 64 GB Mac mini rows have the published file name. hf_repo and hf_file in scores.csv give the published files, matched by SHA-256. Mistral 5 Nano requested high reasoning (reasoning_effort high), its default.

## Reading the files

The two settings CSVs are also in settings.json. Times and results are in the original score and run tables. Blank or null means unavailable or inapplicable. Zero is an explicit value.

- context_tokens is the window per slot, shared by input, retained history and reply. reply_limit_tokens caps a single response.
- context_source records the evidence for each attempt. server_log means ordered completion-token counts matched evaluation entries in a session with a recorded window. The match uses sequences, without shared request IDs. launch_record means a dated start record specifies the window. launch_script gives the window requested in the launcher. Neither launch source confirms the allocation. provider_unknown means no window was recorded. The setup columns with these names count attempts.
- parameters contains the recorded request options. temperature, top_p, top_k, min_p and penalties describe sampling. Missing options do not establish their effective defaults. reasoning_request records overrides. A nonempty reasoning field shows returned text. Its absence cannot establish internal computation. matched_reply_records counts only replies linked to selected attempts.
- version_source and parameter_source describe the evidence for the runtime and request. first_utc and last_utc are the first and last dates of the selected results. sha256 and second_sha256 identify model files where known. model_file is the loaded filename, or the first part of a split file.
- request_timeout_s is the configured request timeout in seconds. It does not determine the score. batches counts selected result groups, not server restarts. flags_source applies to common_flags and placement_and_extra_flags. These selected options describe requests, not proof of actual placement, kernel use or memory consumption. Layer counts do not imply exclusive GPU use.
- Observed fields describe surviving sessions only. slots_observed is the parallel slot count. kv_unified_observed is the unified cache flag. batch_observed and ubatch_observed are batch and microbatch sizes. kv_types_observed lists key and value types. threads refers to CPU threads, with threads_source indicating the evidence.
- job_hash is the recorded task fingerprint if available. seed comes from the scoring script where known. prompt_tokens_by_reply lists input counts in order. over_limit_request_tokens records a rejected request. failure_note marks partial histories. missing_reply_sequences counts attempts without matching reply records. No hidden answers, private inputs or raw conversations are included.
