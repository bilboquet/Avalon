# Test branch: `main` + bilboquet's open PRs

`main` at `3b8b5657e` (13 Dec., with #140, #141, #155, #156) plus our nine open PRs, one commit each:

| PR | change | switch (default) |
|---|---|---|
| #133 | a partial restore of a hybrid memory keeps the KV rows lent to the MoE cache (rebased on #141's `kv_release_all()`) | `LLAMA_STATE_PARTIAL_KEEP_LENT` (on) |
| #131 | Q4_K experts take the fused gate-up + down kernel | `GGML_CUDA_MOE_GU_DOWN_Q4K` (on) |
| #132 | the experts' weighted reduction reads 4 columns a thread | `GGML_CUDA_MOE_WRED_X4` (on) |
| #142 | fused top-k fits the workgroup cap at 4 and 5 rows | `GGML_CUDA_TOPK_FUSED_FIT=1` (off) |
| #143 | grouped expert product picks its tile width from the experts' mean rows, RDNA2 too | `GGML_CUDA_MOE_GROUPED_TILE_ROWS=1` (unset: as `main`) |
| #144 | router top-k of 256 experts in the hosted block's entry kernel | `GGML_CUDA_MOE_ROUTER_256=1` (off) |
| #145 | GDN float products launched without the barrier behind the quantized ones | `GGML_CUDA_MM_AO=1` (off) |
| #146 | Qwen4 HC K3 chained behind K1K2 without the barrier | `GGML_CUDA_HC_CHAIN=1` (off) |
| #147 | drain the deferred cache admissions on the host before the first deferring hosted layer (ROCm 10.2 hang) | `GGML_CUDA_MOE_DEFER_DRAIN` (on) |

Each switch set to 0 (or left unset for the off ones) gives `main`'s behaviour for that PR, so one build can measure each PR alone.

## What was measured, and where

Only on one RX 6800 XT (gfx1030, RDNA2), ROCm 10.2, Qwen4-35B-A3B Q4_K (`hc_ffn_*` in Q8_0), MTP draft, `-c 409600`,
expert cache with KV lending, every switch above on. Against the previous tree (`1e9a6d470` + the same PRs), 14 Dec.:
expert verification (`GGML_CUDA_MOE_CACHE_VERIFY=1`, #140's 82k then 239k scenario) 0 failed of 6,223 checks;
replays in A B B A +0.3 / +0.5 % total time (controls 1.4 % apart); 4 replay sets × 2 passes with no error and no
repeated output. Per-PR numbers are in each PR.

## What would help

Any card other than an RX 6800 XT, RDNA3 and NVIDIA above all: the same replay or `llama-bench` run with all switches on
against all off (`GGML_CUDA_MOE_GU_DOWN_Q4K=0 GGML_CUDA_MOE_WRED_X4=0 LLAMA_STATE_PARTIAL_KEEP_LENT=0
GGML_CUDA_MOE_DEFER_DRAIN=0`), then one switch at a time where the totals differ; and a run with
`GGML_CUDA_MOE_CACHE_VERIFY=1` (any failed check is a bug). Please report on the PR concerned, or on this branch.
