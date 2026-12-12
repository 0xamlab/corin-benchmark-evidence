# Corin Official Agentic Benchmark Evidence (`v2026.12.12`)

Public execution artifacts, official evaluator outputs, sealed construction recordings, validated trajectory archives, and SHA-256 digests for **Corin** (`v0.8.8`, Corin AI — [https://corin.ai](https://corin.ai), `hello@corin.ai`) across five official agentic benchmarks:

1. **CMU TheAgentCompany `v1.0.0`** (`175 / 175` tasks): **`65.91%` Official Composite Score** · **`97 / 175` (`55.43%`) Perfect Completions** · `$0.38/task`
2. **Microsoft STATE-Bench `v0.8.1`** (`150` test tasks × `5` runs = `750` trajectories): **`75.33%` Task `pass@1`** · **`64.00%` Official `pass^5`** · `4.21/5.0` Mean UX (`state_bench_v0.8.1_gpt54`)
3. **Sierra Hyper-τ `v1.0.2`** (`53 / 53` sealed construction tasks): **`27.98%` Overall `final_test_reward`** (`Airline+ 51.08%`, `Retail+ 60.20%`, `Telecom 40.87%`, `Banking 16.29%`) · `6.42 min/task` build time · `$2.62/task` build cost · `0.59×` serve-credit budget ratio
4. **Sierra τ-bench `1.x` 4-Domain Text Frame** (`375` tasks × `4` trials = `1,500` `tau2 submit validate`-verified trajectories): **`84.50%` Airline / `84.65%` Retail / `91.89%` Telecom / `40.72%` Banking Knowledge-97 `Pass^1`** (`75.44%` 4-Domain Macro `Pass^1` / `63.70%` `Pass^4`)
5. **Berkeley BFCL V4** (`5,106 / 5,106` official `all_scoring` cases at `6ea5797`): **`85.92%` Overall Accuracy** · **`78.00%` Multi-Turn** · **`93.50%` Tool Abstention / Irrelevance Detection**

## Release Assets (`v2026.12.12`)

All raw archives are hosted under [Releases → `v2026.12.12`](https://github.com/0xamlab/corin-benchmark-evidence/releases/tag/v2026.12.12):

- `outputs.zip` — Official Microsoft STATE-Bench `v0.8.1` archive (`750` scored trajectories + `3` domain `metrics.json` + `150` `per_task_metrics` JSONs)
- `corin_tau2_v1_375x4_packages.tar.gz` — Sierra `tau2 submit prepare` & `tau2 submit validate` packages (`1,500` trajectories across Airline, Retail, Telecom, and Banking Knowledge-97 + 144-vs-97 task-hash manifest)
- `corin_hyper_tau_v1.0.2_sealed_53.tar.gz` — All `53 / 53` sealed Hyper-τ `v1.0.2` recordings + per-task operational CSV
- `corin_bfcl_v4_5106_results_and_scores.tar.gz` — Native BFCL V4 `result/`, `score/`, and `data_*.csv` outputs (`5,106` cases)
- `corin_tac_v1.0.0_175_tasks_evidence.tar.gz` — All `175` official `/utils/eval.py` JSONs and gzipped trajectories for CMU TheAgentCompany `v1.0.0`
- `FROZEN_CONFIGURATION_MANIFEST.json` & `SHA256SUMS.txt`
