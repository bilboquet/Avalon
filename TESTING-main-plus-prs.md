# Test branch: `main` + bilboquet's open PRs

`main` at `8de3d527f` (14 Dec., with #70, #133, #158, #163) plus our eight open PRs on
[freriadoc/Avalon](https://github.com/freriadoc/Avalon), one commit each. One build measures each PR alone: every
change sits behind its own switch.

**Results are welcome on the PR concerned, upstream** (links below), so the maintainer sees them where he decides; a
run with all of them, on the most recent one or on [#147](https://github.com/freriadoc/Avalon/pull/147).

## The PRs

Measured on one RX 6800 XT (gfx1030), ROCm 7.14.1 and/or 10.2, Qwen4-35B-A3B Q4_K, MTP draft, one slot, 46-request
agentic replays, same binary with the switch on against off. "Step" is the MTP decode step. Details in each PR.

| PR | change | switch (default) | gain measured here | KLD |
|---|---|---|---|---|
| [#131](https://github.com/freriadoc/Avalon/pull/131) | Q4_K experts take the fused gate-up + down kernel (Q4_K only: no effect on IQ4_K or other expert types) | `GGML_CUDA_MOE_GU_DOWN_Q4K` (on) | step −1.8 to −2.9 % | 0.0185 against 0.0183 between two runs of the original: noise |
| [#132](https://github.com/freriadoc/Avalon/pull/132) | the experts' weighted reduction reads 4 columns a thread | `GGML_CUDA_MOE_WRED_X4` (on) | prefill −2.2 % | 0, same bits |
| [#133](https://github.com/freriadoc/Avalon/pull/133) | a partial restore of a hybrid memory keeps the KV rows lent to the MoE cache | `LLAMA_STATE_PARTIAL_KEEP_LENT` (on) | merged into `main` on 14 Dec. | no compute change |
| [#142](https://github.com/freriadoc/Avalon/pull/142) | fused top-k fits the workgroup cap at 4 and 5 rows | `GGML_CUDA_TOPK_FUSED_FIT=1` (off) | step −0.9 % | 0 |
| [#143](https://github.com/freriadoc/Avalon/pull/143) | grouped expert product picks its tile width from the experts' mean rows, RDNA2 too | `GGML_CUDA_MOE_GROUPED_TILE_ROWS` (on; `=0` off) | short prompts' prefill −6.5 %, replay −2.6 % | 0.0450 with, 0.0459 without |
| [#144](https://github.com/freriadoc/Avalon/pull/144) | router top-k of 256 experts in the hosted block's entry kernel | `GGML_CUDA_MOE_ROUTER_256=1` (off) | step −1.1 % | 0 |
| [#145](https://github.com/freriadoc/Avalon/pull/145) | GDN float products launched without the barrier behind the quantized ones (HIP) | `GGML_CUDA_MM_AO=1` (off) | step −0.9 to −1.1 % | 0 |
| [#146](https://github.com/freriadoc/Avalon/pull/146) | Qwen4 HC K3 chained behind K1K2 without the barrier (HIP) | `GGML_CUDA_HC_CHAIN=1` (off) | step −2.4 to −2.6 % | 0 |
| [#147](https://github.com/freriadoc/Avalon/pull/147) | drain the deferred cache admissions on the host before the first deferring hosted layer | `GGML_CUDA_MOE_DEFER_DRAIN` (on) | cost ±0.5 %; removes a hang (ROCm 10.2, first text batch after an image batch) | no compute change |

**Why on or off by default.** On: the output does not change (same bits, or a KLD within run-to-run noise) and the
gain is clear (#131, #132, #143), or it fixes something (#133, #147). Off: it changes the order in which kernels are
launched (#145 and #146 drop the AQL barrier, HIP only), or it was measured on one card only and could be on once
another card confirms it (#142, #144). Turning those on elsewhere is the main thing we cannot test.

**Together.** #142 - #146 measured as one series on `main` (11 Dec., ROCm 10.2): total time −3.4 to −4.5 %, step
−3.7 to −5.2 %, prefill −1.8 to −2.1 %, KLD 0 (identity pass). The nine together (#133 included, on `3b8b5657e`), all switches on
against all off (14 Dec., ROCm 10.2, A B B A, two 46-request replays at equal volume):

| replay | prefill | step | total time | controls apart |
|---|---|---|---|---|
| agentic code review | −9.4 to −9.6 % | −5.3 to −6.3 % | −7.1 to −8.4 % | 0.6 % |
| prefill-heavy | −7.3 to −7.4 % | −5.2 to −6.5 % | −6.3 to −8.4 % | 1.7 % |

Whole set −8.2 / −8.0 %, reproduced the same afternoon at −7.3 / −7.4 %; draft acceptance unchanged (0.70 - 0.72),
no error.

**Our speed** with this branch and the command line below (14 Dec., all switches on, real C++ sources as the prompt,
no prompt cache, 512 tokens generated; the first 2k run, a warm-up at 1,898 t/s, left out):

| context | prefill | generation | draft accepted |
|---|---|---|---|
| 2k tokens | 2,507 t/s | 153 t/s | 72 % |
| 30k tokens | 2,485 t/s | 139 - 149 t/s | 64 - 69 % |
| 135k tokens | 2,445 - 2,449 t/s | 132 - 138 t/s | 65 - 68 % |

On the agentic replays: ~2,200 t/s prefill and ~146 t/s generation on average (6.7 - 6.9 ms a token).

**This branch itself** (15 Dec., RX 6800 XT, ROCm 10.2, against the previous tree `3b8b5657e` + the same PRs): expert
verification (`GGML_CUDA_MOE_CACHE_VERIFY=1`, #140's 82k then 239k scenario) 0 failed of 6,405 checks; replays
A B B A neutral (prefill −0.3 to +0.0 %, total time −1.2 to +2.5 %, controls 1.0 - 1.5 % apart); 4 replay sets × 2
passes without error or repeated output; KLD against Q8_0 0.0476 (`-b 2048`) / 0.0460 (`-b 4`), 0.0468 / 0.0457 with
`GGML_CUDA_HC_CHAIN` off (± 0.0014), the same as the previous tree. On this `main`, turning one switch off at a time:
`GGML_CUDA_MOE_WRED_X4=0` prefill +0.3 to +0.7 %, `GGML_CUDA_MOE_GROUPED_TILE_ROWS=0` prefill +2.2 to +3.0 %, total
time within noise for both. Since 15 Dec. this is the tree our own service runs.

## Our command line

ROCm 10.2, RX 6800 XT (16 GB), 128 GB of RAM (the experts not on the GPU are served from it). The model is Qwen4-35B-A3B Q4_K with `hc_ffn_*` in Q8_0 (now Avalon's
default), the draft is an MTP Q8_0 head; we also pass `--spec-draft-vocab` with our own token list (optional, left out
below).

```sh
export GGML_CUDA_MOE_ROUTER_256=1 GGML_CUDA_HC_CHAIN=1 GGML_CUDA_MM_AO=1 GGML_CUDA_TOPK_FUSED_FIT=1 \
       GGML_CUDA_MOE_GROUPED_TILE_ROWS=1 GGML_CUDA_MOE_CACHE_DEFER=0 GPU_MAX_HW_QUEUES=2 HSA_ENABLE_SDMA=1
export GGML_CUDA_MOE_SPLIT=0 GGML_MOE_HOSTED_MAX_ROWS=2320 GGML_CUDA_MOE_CACHE_RESERVE_MB=1024 \
       LLAMA_ARG_SPEC_DRAFT_SAMPLING=probabilistic
llama-server -m Qwen4-35B-A3B-Q4_K-00001-of-00003.gguf \
  -c 409600 --cache-ram 16384 -b 4096 -ub 4096 -fa on -ctk q8_0 -ctv q4_0 --jinja --parallel 1 \
  -md mtp-Qwen4-35B-A3B-Q8_0.gguf --spec-type draft-mtp --spec-draft-n-max 4 \
  -ubd 256 -ctkd q8_0 -ctvd q8_0 --mmproj mmproj-Qwen4-35B-A3B-Q8_0.gguf --no-mmproj-offload
```

`GGML_CUDA_MOE_CACHE_DEFER=0` here, so #147 is not exercised by this line; `GPU_MAX_HW_QUEUES=2` is what #145 and
#146 were measured with.

## What would help

Any card other than an RX 6800 XT, RDNA3 and NVIDIA above all:
- the same replay or `llama-bench` run with all switches on against all off (`GGML_CUDA_MOE_GU_DOWN_Q4K=0
  GGML_CUDA_MOE_WRED_X4=0 LLAMA_STATE_PARTIAL_KEEP_LENT=0 GGML_CUDA_MOE_DEFER_DRAIN=0
  GGML_CUDA_MOE_GROUPED_TILE_ROWS=0`, the optional ones unset), then one switch at a time where the totals differ;
- a run with `GGML_CUDA_MOE_CACHE_VERIFY=1`: any failed check is a bug;
- the numbers posted on the PR concerned upstream (table above).
