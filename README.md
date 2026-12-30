# qwen4-35b-a3b-r9700-radiance

[![Release](https://img.shields.io/badge/release-r9700--v3.1.0-brightgreen.svg)](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v3.1.0)
[![Verified GPU](https://img.shields.io/badge/verified%20GPU-r9700--v3.1.0-brightgreen.svg)](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v3.1.0)
[![HuggingFace RAD2](https://img.shields.io/badge/HuggingFace-IQ8R--HQ%20RAD2-yellow.svg)](https://huggingface.co/Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ)
[![Source Model](https://img.shields.io/badge/Base-AtomicChat%20Uncensored-orange.svg)](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF/tree/main/bf16)
[![Docker](https://img.shields.io/badge/ghcr.io-qwen4--35b--a3b--r9700--radiance:v3.1.0-blue.svg)](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/pkgs/container/qwen4-35b-a3b-r9700-radiance)
[![License](https://img.shields.io/badge/engine%20license-Apache--2.0-lightgrey.svg)](LICENSE)

> [!IMPORTANT]
> **`r9700-v3.1.0` / `v3.1.0` (Branch `feat/v3.1.0-ling33-backports`, code [`26c42c0a`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/26c42c0a) — Track-4 Dual-R9700 GPU Verified):**
> - **Cross-Engine Backports ([`26c42c0a`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/26c42c0a)):** Proportional thinking budget `effective_thinking_budget()` (`RADIANCE_THINK_MAX_FRAC=0.75`), `RADIANCE_DRY_RESET_ON_THINK_CLOSE=1`, `RADIANCE_THINK_HESITATION_MAX_NGRAM_REPEAT=3`, `RADIANCE_THINK_HESITATION_MIN_TOK=384`, `RADIANCE_THINK_SOFT_CLOSE_FRAC=0.65`, `!staging_` guard on `Ctx::ct_on()`, NUMA-scaled `prefault()` launch barrier with `64 MiB` `MADV_POPULATE_WRITE` chunking, `allow_trigger` lazy grammar deferral inside `<think>`, `GbnfProgram::kMaxMasks=4096`, bounded `O(1)` `SchemaCache` LRU (`256` entries / `64 MiB`), `RADIANCE_MEDIA_DECODE_CACHE=1` `DecodeCache`, `YUVJ*→YUV*` `swscaler` fix, and `RAD_HAVE_VISION_DIGEST=1` FIPS 180-4 SHA-256 `VisionCache` generalized for untyped single-segment image towers.
> - **Offline & Host Test Suite (`26c42c0a`):** **`222/222` Rust tests**, **`10/10` CTest suites**, and **`1/1` uncontended `hostbench_test_perf` (`2.38 s`)** passed.
> - **Docker Context ([`3760665a`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/3760665a)):** `.dockerignore` excludes `target`, `docs`, `assets`, and chart scripts from the build context.
> - **Track-4 Live Dual-R9700 GPU Verified (`v3.1.0`):** Boot `13.3 s` (`30.74 GiB`/card, `11.12 GiB` KV = `2,009,968` tok / `3.8` `512K` sessions), `c=1` median **`220.57 tok/s`** (`0.040–0.064 s` TTFT, `bench_track4.py` 256t SSE), `c=4` agg **`504.29 tok/s` (`552.54 tok/s` sum stream)**, `30.1K` cold prefill **`11,247.5 tok/s`** (`2.679 s` cold, **`0.153 s` warm** / `28,672` cached, needle PASS), Vision `0.0705 / 0.0563 s` (`I vision cache reused 2 image(s), 3147456 bytes retained`, **`0` `swscaler`**), `THINK_MAX_FRAC=0.75` (`193/256` tok, `176` content chars), and `KFD=0`.

> [!NOTE]
> **Verified GPU Baseline `r9700-v3.0.0` (`v3.0.0`, Smart `exact` + DRY):** Cold load **`17.4 s`** (`16.58 s` in `v300_final_smart.json`), 248K GBNF vocab index **`64 ms`** (`-32%` vs `v1.2.0`), `bench c1` **`313.20 tok/s`** (`cardclock --seed 42`: **`279.1` win / `7.70 ms` step**, beating `v2.0.0` at equal clocks), `bench c4` **`590.44 tok/s`** (**`14.48 ms` step**), `16K / 64K / 250K` cold prefill **`11,275.9 / 11,406.7 / 10,719.5 tok/s`** (`+5.1%` at `250K` vs `v2.0.0` Smart), `250K` warm TTFT **`0.180 s`** (needle PASS), and `kld-ref` exact parity (**`0.018040` mean KLD / `96.456%` top-1 / `3.7042` PPL**).

Custom fork of [StillDeadcode/radiance](https://codeberg.org/StillDeadcode/radiance) (`v2.6.0`) tuned for **Qwen4-35B-A3B Uncensored** ([`AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF` (`bf16/`)](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF/tree/main/bf16)) on **dual AMD Radeon AI PRO R9700 (`gfx1201`, 64 GiB VRAM)** + **dual Intel Xeon Platinum 8160** AVX-512 hosts over PCIe 3.0 x16, with **host CPU & CLI tool subsystems rewritten in Rust (`crates/`, 14 domain crates + `rad-ffi`: `90,925` LOC / `2.94 MB` = `25.5%` of authored host bytes / `34.0%` of host LOC)** while keeping RDNA4 HIP device kernels tuned for `gfx1201` (`libr4d.so`).

- **Pre-built model weights (Hugging Face):** [`Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ`](https://huggingface.co/Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ) ([`qwen4-35b-a3b-uncensored-iq8r-df2.rad`](https://huggingface.co/Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ/resolve/main/qwen4-35b-a3b-uncensored-iq8r-df2.rad) DFlash2 & [`qwen4-35b-a3b-uncensored-iq8r-mtp.rad`](https://huggingface.co/Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ/resolve/main/qwen4-35b-a3b-uncensored-iq8r-mtp.rad) MTP)
- **Docker Registry (GHCR):** [`ghcr.io/drwolfen/qwen4-35b-a3b-r9700-radiance`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/pkgs/container/qwen4-35b-a3b-r9700-radiance) — image tags: `:v3.1.0` (`:latest`, Track-4 verified) · `:v3.0.0` · `:v2.0.0` · `:v1.2.0`
- **Git / Release Tags:** [`r9700-v3.1.0`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v3.1.0) (Latest Verified GPU) · [`r9700-v3.0.0`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v3.0.0) · [`r9700-v2.0.0`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v2.0.0) · [`r9700-v1.2.0`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v1.2.0)
- **Quantization recipe:** [`data/recipes/qwen4-35b-a3b-uncensored-iq8r-hq.recipe`](data/recipes/qwen4-35b-a3b-uncensored-iq8r-hq.recipe) (`54.22 GiB` with DFlash2 drafter; PLE n-gram `0x3ba8` pinned in NUMA-0 host RAM `19.07 GiB`; trunk + experts 100% VRAM-resident `17.98 GiB/card`; `10.73 GiB/card` `i8` KV = `1,936,388` tokens = `3.7` full `512K` sessions)
- **Release changelog:** [`CHANGELOG.md`](CHANGELOG.md)
- **Audits:** [`docs/AFFINITY_PORT_AUDIT.md`](docs/AFFINITY_PORT_AUDIT.md) · [`docs/PEER_ENGINES_AUDIT.md`](docs/PEER_ENGINES_AUDIT.md)

---

## Performance Progression Across Releases (`v1.0.0` → `v3.1.0`)

> **Reading direction across charts:** Throughput curves and speedups (**`tok/s`** and relative **`x`**) are **higher is better (`↑`)**. Latency and build times (**warm TTFT `s`** and **GBNF vocab index `ms`**) are **lower is better (`↓`)**. Chart generator: [`scripts/gen_perf_charts.py`](scripts/gen_perf_charts.py). Marked red dashed vertical line shows the **Reasoning & Anti-Loop Change** (`tp-wire: exact`, `reasoning-effort-map: high=xhigh`, `thinking-token-budget: 12288`, `DRY 0.5@1.75`, `presence-penalty: 0.35`). The green **`v3.1.0`** column plots Track-4 GPU verification (`c1 220.57 / c4 504.29 tok/s`, `30.1K pp 11,247.5`, `VisionCache 3.15 MB`).

![Decode Throughput Progression (c4 & c1) Across Releases](docs/assets/perf-decode-progression.svg)

![Prefill Throughput (4K–250K) & Latency Progression](docs/assets/perf-prefill-startup.svg)

![Host C++ to Rust Rewrite Speedups (v1.2.0 to v2.0.0 Pass 1 & Pass 2, v3.1.0 Verified)](docs/assets/perf-cpu-rust-rewrite.svg)

### Verified Benchmarks (`v3.1.0` Track-4 & `v3.0.0` vs `v2.0.0` vs `v1.2.0`, Dual R9700 `gfx1201`, 235 W cap)

> `v3.1.0` (`26c42c0a`) passed `222/222` Rust, `10/10` CTest suites, `hostbench_test_perf` (`2.38 s`), and Track-4 GPU verification (`13.3 s` load, `c1 220.57` / `c4 504.29` [`552.54 sum`], `30.1K pf 11,247.5` / `0.153 s` warm, `VisionCache` `0.07/0.06 s` `3.15 MB` reused, `0` `swscaler`, `THINK_MAX_FRAC=0.75` `193/256`, `KFD=0`).

| Metric | `v3.0.0` Final (`exact` + DRY) | `v2.0.0` Smart (`exact` + DRY) | `v2.0.0` (`wht6` prefill) | `v1.2.0` (`d=3`, baseline) |
|---|---|---|---|---|
| **Cold model load / 248K GBNF vocab index** | **17.4 s** (`16.58 s` bench) / **64 ms** (`-32%` vs C++) | 17.9 s / 78–83 ms | 18.012 s / 78–83 ms | 18.651 s / 90–98 ms |
| **Single-stream decode (`c1`, `bench` / `cardclock --seed 42`)** | **313.20 tok/s** (**279.1** win / **7.70 ms** step) | 292.61 tok/s (278.4 win / 7.82 ms) | 298.24 tok/s (281 win / 7.78 ms `s=42`) | 302.65 tok/s (`269.4` `cardclock`) |
| **4-stream decode (`c4`, `bench` / `cardclock`)** | **590.44 tok/s** (**570.3** win / **14.48 ms** step) | 563.43 tok/s (592.4 win / 14.43 ms) | **661.61 tok/s** (`14.50 ms` `s=42`) | 662.08–670.26 tok/s |
| **Prefill (`4K / 16K / 64K` exact wire)** | **10,070 / 11,276 / 11,407 tok/s** | 10,104 / 11,004 / 10,891 tok/s | 11,207 / 12,273 / 12,173 tok/s | 11,602 / 12,326 / 12,064 tok/s |
| **Prefill (`250K` cold / warm TTFT, needle PASS)** | **10,719.5 tok/s / 0.180 s** (`+5.1%` vs `v2.0.0` Smart) | 10,203.0 tok/s / 0.255 s | **11,324.3 tok/s** / 0.229 s | 11,006.2 tok/s / 0.238 s |
| **KLD vs BF16 (`1,157` pos)** | **0.018040 mean** (`96.456%` top-1, PPL `3.7042`) | **0.018040 mean** (`0` `LOSSY` steps) | 0.018040 mean (`96.456%` top-1) | 0.018040 mean (`96.456%` top-1) |
| **Verification (`Cargo` / `ISA` / `CTest` / `ELF` / `autodiagnose`)** | All 15 crates PASS / 0 / 239/239 / 0 / 4/4 | 176 / 0 / 253 / 0 / 4/4 | 176 / 0 / 253 / 0 / 4/4 | — / — / 253 / 0 / 4/4 |

---

## Rust Rewrite & `gfx1201` Kernel Architecture

### Rust Rewrite & Language Breakdown (`v3.0.0` → `v3.1.0`)

- Radiance ships ~`10.3 MB` of HIP GPU kernels (`libr4d/`, `libr3d/`, `libhalo/`, `libgeneric/`), ~`27 MB` of C++ emulation/unit tests (`tests/`) and generated UCD/dashboard tables, plus `arch/*.cpp` model graphs.
- `.gitattributes` marks generated UCD/UI C++ files (`dashboard_page.h`, `unicode_norm_data.cpp`, `tokenizer_ucd.cpp`, `tokenizer_grapheme_ucd.cpp`) as `linguist-generated=true`.
- In `v3.0.0`, dead `RAD_WITH_RUST` C++ fallbacks (`-3,089` LOC across 45 `core/` files) were stripped, duplicated host modules were wired unconditionally to Rust (`rad-format`, `rad-sample`, `rad-text`, `rad-kld`, `rad-place`, `rad-mem`, `rad-sched`, `rad-diag`, `rad-server`, `rad-mm`), `config.cpp`/`chatparse.cpp`/`tokenizer_regex.cpp`/`sampler.cpp`/`diagnose.cpp`/`oai.cpp`/`fleet.cpp` were ported, and `crates/rad-tools` consolidated the CLI utilities (`rad-info`, `rad-kbench`, `rad-gbnf-check`, `rad-chatparse`, `rad-tokcheck`, `rad-sidecar`, `rad-add-vision`, `rad-yaml`, etc.).
- **Measured non-generated codebase shares (`v3.0.0`):** Rust = **`2,942,570` B (`90,925` LOC)** (`5.4%` repo-wide incl. HIP/tests, **`6.7%`** excl. `.hip` kernels, **`25.5%`** of authored host `crates + core + tools` bytes, **`34.0%`** of authored host LOC). Remaining C++ in `libr4d`/model graphs stays C++20/HIP intentionally for `gfx1201` RDNA4 wave32 kernels.
- **`v3.1.0` (`26c42c0a`):** Extended `crates/rad-sample/src/{lib,sampler}.rs` with thinking safety parity (`effective_thinking_budget`, `RADIANCE_DRY_RESET_ON_THINK_CLOSE`, `RADIANCE_THINK_HESITATION_*`, `RADIANCE_THINK_SOFT_CLOSE_FRAC`, think-boundary piece detection) — **`222/222` Cargo workspace tests** pass.

### `gfx1201` (RDNA4 / Infinity Cache / Wave32) Kernel Optimizations (`v3.0.0`)

Audited across `libr4d`, `libgeneric`, `libhalo`, and `arch/common` with **0 real ELF `.hip_fatbin` register-spill regressions** across all 8,644 compiled kernels (`r4d_selftest` + `4/4` `--autodiagnose` `op_oracle 128/128` + `kld-ref` exact parity):

1. **L2 / 64 MB Infinity Cache retention (`libr4d/r4d_moe.hip`, `libr4d/r4d_logits_gemm_i8.hip`, `libr4d/r4d_gdn_recurrent_update_k128_v128_bf16_fp32state.hip`):** Locked `RADIANCE_MOE_NT_LOAD=0` and `RADIANCE_LOGITS_NT_LOAD=0`, kept selective `RADIANCE_GDN_RU_NT_MB=16` (`-0.16 ms` at `c1` and `-0.22 ms` at `c4` on A/B), and restored `r4d_lm_row.h` stride `(used + 15) & ~15`. Tested `TH_LOAD_NT_HT` in `libr4d/r4d_prefetch.hip` via seeded `cardclock.py`, measured `+0.11 ms` slower `c1` step time vs cached `p[i]`, and retained cached `p[i]`.
2. **Dead HC quantize allocation & store elimination (`arch/common/rad_block_hc.h`, `libr4d/r4d_hc_bf16.hip`, `libhalo/halo_hc_read.hip`):** Dropped dead `.plain.q8`/`.plain.s8` buffer allocations and global writes when `!q`, plus switched `hc_add`/`hc_project`/`wave_dot_{lds,swz}` accumulators to `fmaf`.
3. **Wave32 coalesced RoPE/norm & attention decode/prefill (`libgeneric/gen_qk_norm_rope_gate.hip`, `libr4d/r4d_attn_{decode,prefill}_h256_gqa6.hip`):** Replaced barrier patterns with `gen_lds_barrier()`, hoisted `inv_k`/`inv_v`, coalesced `uint32_t` stores, enabled `ldg_u16` and `GPREV4` decode paths.
4. **PLE zero-bounce `b_embd` & vector embed gather (`arch/common/rad_block_ple.h`, `core/runtime/issue.cpp`, `libgeneric/gen_model_bf16.hip`, `libgeneric/gen_rows.cpp`):** Vectorized `embed_lookup_q_bf16` (`V=16`) and marked `b_ids_dev` + `b_embd` as `RAD_BUF_PERSIST` while keeping `--ngram-placement disk/ram` liveness intact.
5. **Prefill MoE 64-row down-projection tile (`libr4d/r4d_moe.hip`):** Enabled `dmt=4` 64-row down prefill tile for `i8a8h` (`W4==0 && I8`), driving `+2.5%` to `+5.1%` faster cold prefill across `16K`–`250K`.

---

## Complete Patch Catalog (v1.0.0 -> v3.1.0)

### v3.1.0 — Cross-Engine Thinking Safety, `prefault()` Barrier, Schema LRU & Vision Caches

> **Links:** [Release `r9700-v3.1.0`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v3.1.0) · [Changelog `v3.1.0`](CHANGELOG.md#v310---2026-12-29) · **Status:** Offline `222/222` Rust + `10/10` CTest + `hostbench_test_perf` (`2.38 s`) + **Track-4 GPU verified (`13.3 s` load, `c1 220.57` / `c4 504.29`, `30.1K pf 11,247.5`, `VisionCache 3.15 MB`, `0` `swscaler`, `KFD=0`)**.

| Patch ID | Commit | Files / Symbols | Technical Mechanism & Verified Result |
|---|:---:|---|---|
| **`P3.1-1`** | [`26c42c0a`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/26c42c0a) | `core/sample/sampler.{h,cpp}`, `core/sample/sample_rust_ffi.h`, `crates/rad-sample/src/{lib,sampler}.rs`, `Dockerfile` | **Thinking Safety & Anti-Loop Defaults:** Added `effective_thinking_budget()` (`RADIANCE_THINK_MAX_FRAC=0.75`, clamped `[0.0, 0.95]`, applies when `max_tokens >= 128`), `Sampler::attach_vocab()` think-boundary piece flags (`rad_rust_sampler_is_think_boundary_piece`), `accept_think` tracking, and baked `RADIANCE_DRY_RESET_ON_THINK_CLOSE=1`, `RADIANCE_THINK_MAX_FRAC=0.75`, `RADIANCE_THINK_SOFT_CLOSE_FRAC=0.65`, `RADIANCE_THINK_HESITATION_MAX_NGRAM_REPEAT=3`, `RADIANCE_THINK_HESITATION_MIN_TOK=384` into `Dockerfile`. |
| **`P3.1-2`** | [`26c42c0a`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/26c42c0a) | `core/runtime/ctx.h`, `core/device/aql.cpp` | **`!staging_` Guard & THP `prefault()` Barrier:** Guarded `Ctx::ct_on()` with `!staging_`. Added `online_numa_nodes()`, spawn-all `std::atomic<bool> go` barrier before `MADV_POPULATE_WRITE`, and `64 MiB` chunking in `prefault()` to eliminate `mmap_lock` convoying during THP compaction. |
| **`P3.1-3`** | [`26c42c0a`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/26c42c0a) | `core/sample/{gbnf,grammar}.{h,cpp}`, `tests/gbnf_test.cpp` | **Grammar Trigger Deferral & `O(1)` Schema LRU:** Added `allow_trigger` to `GbnfGrammar::accept_token()` / `GrammarBackend::accept_token()` so lazy grammars skip triggers inside `<think>`; raised `GbnfProgram::kMaxMasks` `512→4096`; replaced `O(N)` `std::map` `SchemaCache` scan with bounded `O(1)` LRU (`std::unordered_map` + `std::list`, `256` entries / `64 MiB`, strong exception safety). |
| **`P3.1-4`** | [`26c42c0a`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/26c42c0a) | `core/mm/{media,processor}.cpp`, `core/vision_cache.h`, `core/vision_tag.h`, `core/server/{http,server}.{h,cpp}`, `core/server/request_scope.h`, `core/transport_scope.h`, `core/engine{,_mm}.{h,cpp}`, `core/CMakeLists.txt`, `tests/vision_cache_test.cpp` | **Vision `DecodeCache`, `YUVJ*` Fix & SHA-256 `VisionCache`:** Added `RADIANCE_MEDIA_DECODE_CACHE=1` LRU `DecodeCache`; mapped `AV_PIX_FMT_YUVJ{420,422,444,440}P→YUV*` before `sws_getCachedContext()`; enabled `RAD_HAVE_VISION_DIGEST=1` (optional `OpenSSL::Crypto` + built-in FIPS 180-4 SHA-256 fallback) and generalized `VisionCache` for `(e.modalities & RAD_MM_IMAGE) != 0` & `seg_at[0] >= 0`. **Offline gates: `222/222` Rust, `10/10` CTest suites PASS.** |
| **`P3.1-D`** | [`3760665a`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/3760665a) | `.dockerignore` | **Build-Context Hygiene:** Excluded `target`, `docs`, `assets`, and chart scripts from the Docker build context. |
| **`P3.1-5`** | [`d93e8e1d`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/d93e8e1d) | `core/server/dashboard_page.h`, `dashboard/THIRD-PARTY-LICENSES.txt`, `tests/ARTIFACTS` | **Dependabot Dashboard Digest Sync:** Re-synced `kPageSources` (`b3af5af4e2f7`), `shadcn 4.24.1` license record, and `tests/ARTIFACTS` SHA-256 (`58b98213...`) so `dashboard_page` and `artifact_sums` pass. |

---

### v3.0.0 — Full Host/Tools Rust Rewrite & `gfx1201` Kernel Optimizations

> **Links:** [Release `r9700-v3.0.0`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v3.0.0) · [Changelog `v3.0.0`](CHANGELOG.md#v300---2026-12-08)

| Patch ID | Commit(s) | Scope / Area | Technical Mechanism & Verified Result |
|---|:---:|---|---|
| **`P3.0-1`** | [`8673e42f`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/8673e42f) | `crates/` (`14` domain crates + `rad-ffi`), `crates/rad-tools`, `core/` | **Full Host & Tools Rust Rewrite (`90,925` LOC / `2.94 MB`):** Stripped `-3,089` LOC dead `RAD_WITH_RUST` C++ fallbacks across 45 `core/` files, unconditionally wired Phase 3A/3B modules (`config`, `regex`, `chatparse`, `sampler`, `diagnose`, `oai`, `fleet`), and added `crates/rad-tools`. All 15 crates PASS, `0` ISA violations, **`64 ms`** 248K GBNF vocab index (`-32%` vs `v1.2.0`). |
| **`P3.0-2`** | [`8673e42f`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/8673e42f) | `libr4d/`, `libgeneric/`, `libhalo/`, `arch/common/` | **`gfx1201` Batch 2A/2B/2C & Prefetch A/B:** Locked `MOE_NT_LOAD=0`, `LOGITS_NT_LOAD=0`, `GDN_RU_NT_MB=16`; dropped dead HC `.plain.{q8,s8}` allocs/writes + `fmaf`; coalesced Wave32 RoPE/norm + `ldg_u16`/`GPREV4` attn; vectorized PLE `embed_lookup_q_bf16` (`V=16`) + `RAD_BUF_PERSIST`; enabled `dmt=4` MoE prefill tile; retained cached `p[i]` after `TH_LOAD_NT_HT` A/B. **`c1 313.20` / `c4 590.44` / `250K 10,719.5 tok/s` (`+5.1%`) / `0.180 s` warm TTFT / `0` spill regressions.** |
| **`P3.0-3`** | [`c59a97e4`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/c59a97e4), [`d2f8bede`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/d2f8bede), [`8eff277e`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/8eff277e) | `Dockerfile`, `.gitattributes`, `scripts/gen_perf_charts.py`, `docs/assets/*.svg`, `docs/benchmarks/` | **OCI Labels, Generated-File Attributes & SVG Charts:** Added OCI source/url labels, marked generated UCD/UI tables `linguist-generated=true`, added dark-theme SVG progression charts with **Reasoning & Anti-Loop Change** annotations, and archived `v300_*` / `kld_v300_*` JSONs. |
| **`P3.0-M`** | [`3441ab4e`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/3441ab4e), [`a8589457`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/a8589457), [`51c2f097`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/51c2f097) | `SECURITY.md`, `dashboard/` | **Security Policy & Dashboard Deps:** Added `SECURITY.md` vulnerability reporting policy and bumped `cross-spawn` (`7.0.6 → 7.1.2`), `minimatch`, and `shadcn` in `/dashboard`. |

---

### v2.0.0 — 13-Crate Host Rust Rewrite + Pass 2 Optimizations

> **Links:** [Release `r9700-v2.0.0`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v2.0.0) · [Changelog `v2.0.0`](CHANGELOG.md#v200---2026-12-08)

| Patch ID | Commit(s) | Scope / Area | Technical Mechanism & Verified Result |
|---|:---:|---|---|
| **`P2.0-1`** | [`bff8754b`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/bff8754b) | `crates/` (`13` crates + `rad-ffi`), `core/rad_rust_ffi.h` | **Pass 1 Host Rust Rewrite (`176/176` Cargo tests):** Ported `rad-core`, `rad-simd`, `rad-io`, `rad-format`, `rad-text`, `rad-sample`, `rad-sched`, `rad-mem`, `rad-place`, `rad-server`, `rad-mm`, `rad-kld`, and `rad-diag` to runtime-dispatched Rust (`librad_rust.a`, `0` ISA violations). |
| **`P2.0-2`** | [`b5fd58e9`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/b5fd58e9) | `crates/rad-text/src/norm.rs`, `crates/rad-mem/src/prefix.rs`, `crates/rad-simd/src/{avx512,avx2}.rs`, `crates/rad-sample/src/gbnf_trie.rs` | **Pass 2 Rust Optimizations:** Zero-alloc `NfcQuick::apply_slice`, bounds-free `chunks_exact(8)` `chain_block_hash` (**`0.86 → 0.38 ns/tok`, `2.26×`**), Muła `VPSHUFB` base64 LUT, and `<=8`-thread `gbnf_pool()` (**`94 → 80 ms`, `-15%`**). |
| **`P2.0-3`** | [`f2b31122`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/f2b31122), [`f375b2af`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/f375b2af) | `Dockerfile`, `docs/benchmarks/`, `CHANGELOG.md`, `README.md` | **Reproducible Docker Build & Paired Verification:** `rustup 1.99.0` offline build, `253/253` CTests, `0` ELF spills, `kld-ref` exact parity (`0.018040`), `250K` cold prefill **`11,324.3 tok/s`**, Smart `exact` + DRY loop-free verification PASS. |

---

### v1.0.0 – v1.2.0 — IQ8R-HQ Recipe, Affinity Pass 1 & DFlash2 `short_block`

> **Links:** [Release `r9700-v1.2.0`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/releases/tag/r9700-v1.2.0) · [Changelog `v1.2.0`](CHANGELOG.md#v120---2026-12-08) · [Changelog `v1.1.0`](CHANGELOG.md#v110---2026-12-08) · [Changelog `v1.0.0`](CHANGELOG.md#v100---2026-12-08)

| Patch ID | Commit(s) | Scope / Area | Technical Mechanism & Verified Result |
|---|:---:|---|---|
| **`P1.2-1`** | [`82512cf6`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/82512cf6) | `arch/qwen4exp_fp8/qwen4exp_fp8.cpp` | **DFlash2 Adaptive `short_block`:** Enabled `dc.short_block = 1` (`dc.short_rows = 4`, kill switch `RADIANCE_DF2_SHORT_BLOCK=0`) and `rad_drafter_short_block(b, m.df.block_lo)`. `d=7` `c4` recovered **`489.82 → 645.81 tok/s` (`+31.8%`)**. |
| **`P1.2-2`** | [`bf2a8982`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/bf2a8982), [`c44f47ec`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/c44f47ec), [`9cc02348`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/9cc02348), [`65578f90`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/65578f90) | `docs/benchmarks/`, `data/recipes/`, `README.md`, `CHANGELOG.md` | **v1.2.0 Release & IQ8R-HQ Documentation:** Archived `v120_*` & `kld_v120.json` (`0.018040` mean KLD / `96.456%` top-1), documented `RAD2` IQ8R-HQ tensor format (`0x3ba8` PLE scale), `RADIANCE_QSA_SCORE_NT=0` (`c4 670.26 tok/s` peak), and Hugging Face setup guide. |
| **`P1.1-1`** | [`0848e873`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/0848e873) | `core/device/{aql.cpp,device.h,dispatch.cpp}`, `core/format/table_copy.cpp`, `core/engine_bringup.cpp`, `core/sched/step_cost.h`, `libr4d/r4d_qsa_score_bf16.hip` | **Affinity Port Pass 1:** `RADIANCE_PLE_NUMA_THP=1` (2 MiB THP + `mbind` on NUMA-0), `RADIANCE_HOST_WAIT_SPIN_US=150`, `RADIANCE_KFD_PREFLIGHT=1`, `RADIANCE_SPEC_RECOVERY_V2=1`, `RADIANCE_QSA_SCORE_NT`. Paired A/B: `c1` **`318.19 → 341.94 tok/s` (`+7.5%`)**, `c4` **`618.01 → 630.95 tok/s` (`+2.1%`)**. |
| **`P1.0-1`** | [`9daa52a9`](https://github.com/drwolfen/qwen4-35b-a3b-r9700-radiance/commit/9daa52a9) | `data/recipes/qwen4-35b-a3b-uncensored-iq8r-hq.recipe`, `docs/` | **Upstream Base (`v2.6.0` / `v1.0.0-upstream`):** Fork base with custom `IQ8R-HQ` recipe (`54.22 GiB` w/ DFlash2), Affinity & peer engine audits, and BF16 KLD reference calibration. |

---

## Hardware & Software Requirements

### Reference Machine Specification (`srv02`)

| Component | Specification |
|---|---|
| **GPUs** | **2 × AMD Radeon AI PRO R9700**, `gfx1201` (RDNA 4, Wave32, TP=2), **`31.86 GiB` VRAM / card** (`63.72 GiB` total), **`235 W` / `-70 mV` UV** |
| **CPU** | **2 × Intel Xeon Platinum 8160** (Skylake-SP), **`48C/96T`**, 2 NUMA nodes, **`AVX-512F/BW`**, **no VNNI/BF16** (`--cpuset-cpus=0-95`) |
| **Host RAM** | **`750 GiB` DDR4** across 2 NUMA nodes (`19.07 GiB` PLE n-gram table pinned in NUMA-0 RAM via `2 MiB` THP) |
| **Interconnect** | Dual PCIe Gen3 x16 host/peer uplinks (`tp-wire: exact` for bit-exact all-reduces) |
| **Host OS & Stack** | **Ubuntu Linux**, **ROCm `10.1.0`** (`ARG ROCM_VERSION=10.1.0-full` in [`Dockerfile`](Dockerfile)), **Rust `1.99.0`**, Docker with `--security-opt seccomp=unconfined`, `GPU_MAX_HW_QUEUES=1`, `--group-add 44 --group-add 992` |

### Minimum Runtime Prerequisites

- **GPUs:** 2 × `32 GiB` `gfx1201` (RDNA 4) GPUs for `TP=2`, `512K` context (`i8` KV = `10.73 GiB/card`, `17.98 GiB/card` trunk + experts). Enable **Above 4G Decoding** and **Resizable BAR** in firmware.
- **RAM:** `>= 64 GiB` system RAM (`19.07 GiB` pinned PLE n-gram table + host caches + OS headroom).
- **Storage:** `>= 60 GiB` fast NVMe for the `54.23 GiB` DFlash2 container (`~110 GiB` if also keeping the MTP variant).
- **Host kernel / Docker:** `amdgpu` driver supporting ROCm `10.1.0` (no host ROCm install required), `video`/`render` group GIDs (`getent group video render | cut -d: -f3` — `44` and `992` on Ubuntu), `--ipc=host`, `--ulimit memlock=-1`, `--security-opt seccomp=unconfined`, and `GPU_MAX_HW_QUEUES=1`.

### CPU ISA Runtime Dispatch (`CpuLevel`, `crates/rad-core/src/isa.rs` & `crates/rad-simd/src/dispatch.rs`)

Release binaries compile host C++ and Rust (`librad_rust.a`) with portable baseline flags (`RAD_CPU_ARCH=portable`, `0` violations under `scripts/audit_cpu_isa.py --mode portable` — zero global `-C target-cpu=native`) so containers never trap with `SIGILL`, then dispatch dynamically at runtime to the highest CPU ISA level supported by the processor and OS:

| Level | Enum Variant | Required x86-64 Features | Compatible CPU Families |
|---:|---|---|---|
| `0` | `Scalar` | baseline `x86-64` (no `popcnt` required) | Any x86-64 CPU |
| `1` | `Sse4` | `popcnt`, `sse4.1`, `sse4.2` | Nehalem, Westmere, pre-AVX Xeons |
| `2` | `Avx` | `popcnt`, `sse4.1`, `sse4.2`, `avx` | Sandy Bridge, Ivy Bridge |
| `3` | `Avx2` | `popcnt`, `avx2`, `fma`, `f16c` | Haswell–Comet Lake, Alder/Raptor/Arrow Lake, Zen 1–3 |
| `4` | `Avx512` *(tested)* | `popcnt`, `avx2`, `avx512f`, `avx512bw`, `avx512dq`, `avx512vl` | **Skylake-SP (Xeon Platinum 8160)**, Cascade/Cooper/Ice Lake-SP, Sapphire/Emerald/Granite Rapids, Zen 4/5 |

---

## Model Format & Quality vs BF16

**Container & on-disk artifacts:** Self-contained Radiance **`RAD2`** (`qwen4exp`, little-endian) containers built from [`AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF` (`bf16/`)](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF/tree/main/bf16), published at [`Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ`](https://huggingface.co/Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ):
- **Active serving file (DFlash2):** [`qwen4-35b-a3b-uncensored-iq8r-df2.rad`](https://huggingface.co/Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ/resolve/main/qwen4-35b-a3b-uncensored-iq8r-df2.rad) (`54.23 GiB` container / `54.22 GiB` weight payload, `21,685` tensors, bundled DFlash2 drafter)
- **MTP variant:** [`qwen4-35b-a3b-uncensored-iq8r-mtp.rad`](https://huggingface.co/Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ/resolve/main/qwen4-35b-a3b-uncensored-iq8r-mtp.rad) (`54.55 GiB` container, native `blk.40` MTP head)
- **Local BF16 reference (build from `AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF` `bf16/` via `rad-convert`):** `qwen4-35b-a3b-uncensored-bf16-mtp.rad` (`106 GiB` on disk)

**Tensor encoding breakdown (`IQ8R-HQ` via [`rad-info`](docs/TOOLS.md) + [`qwen4-35b-a3b-uncensored-iq8r-hq.recipe`](data/recipes/qwen4-35b-a3b-uncensored-iq8r-hq.recipe)):**

| Encoding | Tensors | Size | Share | Covered Components |
|---|---:|---:|---:|---|
| `i8*bf16[1x128]/fwht128` | 20,673 | 32.03 GiB | 59.1% | 256 routed experts, shared experts, attention (`qg/k/v/o`), GDN (`ssm_inz/out`), PLE K/V, DFlash2 linears (Hadamard-rotated symmetric int8, `group=128`, BF16 scale) |
| `fp8_e4m3*bf16[*x*]` | 1 | 19.07 GiB | 35.2% | `blk.1.ple_ngram.weight` in host RAM with exact 1.00x absmax-fitted scale (`2.296875 / 448 = 0.005126953125`, BF16 `0x3ba8`) |
| `bf16` | 844 | 2.17 GiB | 4.0% | Full vision tower (333 tensors), embeddings, RMSNorms, routers, GDN `a/b`, QSA indexer, PLE inject, DFlash2 conv & codebooks |
| `i8*bf16[1x128]` | 1 | 492.58 MiB | 0.9% | `output.weight` (`lm_head`, symmetric int8 `logits_gemm_i8`) |
| `fp8_e4m3*f32[1x64]` + `[1x128]` | 162 | 339.18 MiB | 0.6% | Hyper-connection mixers (`*_hc_up`, `*_hc_down`) & MTP entry projections |
| `u2*f16[1x128]-u8[1x128]` | 1 | 132.62 MiB | 0.2% | `mtp.draft_head.weight` (unused when DFlash2 serves) |

**Quality vs pure BF16 reference ([`docs/benchmarks/kld_v300_final.json`](docs/benchmarks/kld_v300_final.json) / [`kld_v120.json`](docs/benchmarks/kld_v120.json), 6 domains / 1,157 positions):**

| Configuration | Mean KLD | Median KLD | p99 KLD | Top-1 Agreement | PPL (vs 3.7463 BF16 Ref) |
|---|---:|---:|---:|---:|---|
| **`IQ8R-HQ` + `i8` KV (`exact` decode wire)** | **0.018040** | **0.002405** | **0.16489** | **96.46%** (`96.456%`) | **3.7042** (`0.9888x`) |
| `IQ8R-HQ` + `bf16` KV (`exact` decode wire) | 0.018831 | 0.002496 | — | 96.02% | — |
| `IQ8R-HQ` + `i8` KV (`wht6` wire on all ops) | 0.025505 | 0.002522 | — | 94.04% | — |

Per-domain breakdown (`IQ8R-HQ` + `i8` KV, exact wire):

| Domain | Positions | Mean KLD | Median KLD | Top-1 Agreement |
|---|---:|---:|---:|---:|
| `math_proof` | 280 | 0.00900 | 0.001063 | 98.57% |
| `code_cpp` | 389 | 0.01366 | 0.000073 | 97.69% |
| `multilingual_cjk` | 66 | 0.01947 | 0.010050 | 95.45% |
| `reasoning_logic` | 134 | 0.02024 | 0.012754 | 94.78% |
| `json_tool` | 162 | 0.02944 | 0.007574 | 94.44% |
| `systems_rocm` | 126 | 0.03389 | 0.011421 | 92.86% |

---

## Usage, Agent Harness & Hermes Switching Instructions

### 1. Download Weights & Verify Checksums

```sh
pip install -U huggingface_hub
mkdir -p /mnt/fast-storage/Qwen4-35B-A3B-Uncensored-rad

# DFlash2 container (54.23 GiB) + config + checksums
hf download Muoniolalusta/Qwen4-35B-A3B-Uncensored-Radiance-IQ8R-HQ \
  qwen4-35b-a3b-uncensored-iq8r-df2.rad \
  radiance.yaml \
  SHA256SUMS \
  --local-dir /mnt/fast-storage/Qwen4-35B-A3B-Uncensored-rad

cd /mnt/fast-storage/Qwen4-35B-A3B-Uncensored-rad
sha256sum -c --ignore-missing SHA256SUMS
```

### 2. Recommended `radiance.yaml` (Smartest & Anti-Loop Profile)

Matches `/mnt/fast-storage/Qwen4-35B-A3B-Uncensored-rad/radiance.yaml`:

```yaml
server:
  host: 0.0.0.0
  port: 8000
  max-body-mib: 512
cards: [0, 1]
memory:
  gpu-headroom-mib: 128
  pinned-numa-node: 0
  queue-reserve: 4
models:
  qwen4-35b-a3b-uncensored:
    model: /models/qwen4-35b-a3b-uncensored-iq8r-df2.rad
    tp: 2
    tp-wire: exact
    reasoning-effort-map: high=xhigh
    thinking-token-budget: 12288
    temp: 1.0
    top-p: 0.95
    top-k: 20
    min-p: 0.01
    presence-penalty: 0.35
    repeat-last-n: 128
    dry-multiplier: 0.5
    dry-base: 1.75
    dry-allowed-length: 4
    dry-penalty-last-n: 2048
    dry-sequence-breakers: ["\n",":","\"","<",">","="]
    max-model-len: 524288
    max-num-seqs: 4
    max-num-batched-tokens: 2048
    kv-cache-dtype: i8
    ngram-placement: ram
    checkpoint-slots: 32
    checkpoint-interval: 2048
    checkpoint-draft-window: true
    prefix-cache-save: /models/pcache-v120.bin
    draft-coupling: on
    num-speculative-tokens: 3
```

### 3. Docker Run Command

Check `video`/`render` group GIDs (`getent group video render | cut -d: -f3` — `44` and `992` on Ubuntu) and confirm `/sys/class/kfd/kfd/proc/` is empty before launching. Use `:v3.0.0` for verified GPU serving until `:v3.1.0` completes Track-4 verification:

```sh
docker pull ghcr.io/drwolfen/qwen4-35b-a3b-r9700-radiance:v3.0.0

docker run -d --name qwen4-radiance \
  --device=/dev/kfd --device=/dev/dri \
  --group-add 44 --group-add 992 \
  --ipc=host --ulimit memlock=-1 \
  --security-opt seccomp=unconfined \
  --cpuset-cpus=0-95 \
  -e GPU_MAX_HW_QUEUES=1 \
  -e RADIANCE_SPEC_RECOVERY_V2=1 \
  -e RADIANCE_QSA_SCORE_NT=0 \
  -p 8000:8000 \
  -v /mnt/fast-storage/Qwen4-35B-A3B-Uncensored-rad:/models \
  ghcr.io/drwolfen/qwen4-35b-a3b-r9700-radiance:v3.0.0 \
  --config /models/radiance.yaml
```

### 4. Built-in `v3.1.0` Image `ENV` Defaults ([`Dockerfile`](Dockerfile))

| Variable | Default | Purpose |
|---|---|---|
| `GPU_MAX_ALLOC_PERCENT` / `GPU_MAX_HEAP_SIZE` | `100` / `100` | Full-card VRAM allocations and HIP heap growth |
| `RADIANCE_MEDIA_DECODE_CACHE` | `1` | LRU decoded image cache keyed on raw content hash + transform config |
| `RADIANCE_DRY_RESET_ON_THINK_CLOSE` | `1` | Resets DRY match state when closing `</think>` |
| `RADIANCE_THINK_MAX_FRAC` | `0.75` | Caps `thinking_budget` to `floor(max_tokens * 0.75)` when `max_tokens >= 128` |
| `RADIANCE_THINK_SOFT_CLOSE_FRAC` | `0.65` | Triggers soft-close at `65%` of effective thinking budget |
| `RADIANCE_THINK_HESITATION_MAX_NGRAM_REPEAT` / `MIN_TOK` | `3` / `384` | Breaks repeated n-gram hesitation loops after `384` thinking tokens |

### 5. OpenAI API & Reasoning Effort Flags

Qwen4 exposes `reasoning_efforts`: `none`, `minimal`, `low`, `high`, `xhigh`. `radiance.yaml` maps `high=xhigh` without forcing `enable_thinking: true` as an unconditional server default, so `enable_thinking: false` clients return HTTP `200`:

```sh
# Health / capabilities
curl -sf http://127.0.0.1:8000/v1/models

# xhigh reasoning + DRY + thinking budget (smartest profile)
curl -sf http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen4-35b-a3b-uncensored",
    "reasoning_effort": "xhigh",
    "thinking_token_budget": 12288,
    "temperature": 1.0,
    "top_p": 0.95,
    "top_k": 20,
    "min_p": 0.01,
    "presence_penalty": 0.35,
    "repeat_last_n": 128,
    "dry_multiplier": 0.5,
    "dry_base": 1.75,
    "dry_allowed_length": 4,
    "dry_penalty_last_n": 2048,
    "dry_sequence_breakers": ["\n",":","\"","<",">","="],
    "max_tokens": 32768,
    "messages": [{"role": "user", "content": "Compute 17 * 23."}]
  }'

# Non-thinking fast call
curl -sf http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen4-35b-a3b-uncensored",
    "chat_template_kwargs": {"enable_thinking": false},
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "Answer with one word: 2+2=?"}]
  }'
```

### 6. Hermes Agent Switching (`switch-heavy-engine.sh`)

On `srv02`, heavy engines on `:8000` (`qwen4-radiance.service`, `ling33-radiance.service`, `qwen38-radiance.service`, `deepseek-v41-affinity.service`, `nemochonk-radiance.service`) are mutually exclusive and managed cleanly (with KFD process wait, boot default update, Hermes `config.yaml` sync, and gateway restart) via:

```sh
~/.local/bin/switch-heavy-engine.sh status
~/.local/bin/switch-heavy-engine.sh qwen4
# Optional: skip restarting hermes-gateway.service
~/.local/bin/switch-heavy-engine.sh qwen4 --no-hermes-restart
```

Key settings synced from the Hermes `qwen4` profile (`context_length: 524288`, `max_tokens: 32768`, `supports_vision: true`, `image_input_mode: native`, `temperature: 1.0`, `top_p: 0.95`, `top_k: 20`, `min_p: 0.01`, `presence_penalty: 0.35`, `repeat_last_n: 128`, `dry_multiplier: 0.5`, `dry_base: 1.75`, `dry_allowed_length: 4`, `dry_penalty_last_n: 2048`, `dry_sequence_breakers: ["\n", ":", "\"", "<", ">", "="]`, `thinking_token_budget: 12288`, `delegation.heavy_reasoning_effort: low`).

---

## Documentation & License

| Document | Contents |
|---|---|
| [`CHANGELOG.md`](CHANGELOG.md) | Release history (`v1.0.0` → `v3.1.0`) |
| [`docs/QWEN4-35B.md`](docs/QWEN4-35B.md) | Qwen4-35B-A3B conversion, calibration, DFlash2 and serving guide |
| [`docs/AFFINITY_PORT_AUDIT.md`](docs/AFFINITY_PORT_AUDIT.md) | Affinity port audit (`v1.1.0` Pass 1) |
| [`docs/PEER_ENGINES_AUDIT.md`](docs/PEER_ENGINES_AUDIT.md) | Cross-engine peer audit |
| [`docs/GUIDE.md`](docs/GUIDE.md) | Configuration keys, memory/TP/context/speculation tuning, API reference |
| [`docs/TOOLS.md`](docs/TOOLS.md) | CLI tools (`rad-convert`, `rad-info`, `rad-kbench`, `rad-sidecar`, `rad-yaml`) |
| [`SECURITY.md`](SECURITY.md) | Vulnerability reporting policy |
| [`LICENSE`](LICENSE) / [`NOTICE`](NOTICE) | Apache-2.0 engine license & notices |

Engine licensed under [Apache-2.0](LICENSE) (copyright Deadcode and the radiance contributors; keep [`NOTICE`](NOTICE) with copies/derivatives). Model weights retain their respective upstream licenses.
