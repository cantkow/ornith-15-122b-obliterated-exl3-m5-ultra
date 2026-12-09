# Ornith-1.5-122B-OBLITERATED EXL3 4bpw (KL-Safe 8-bit Backbone) + DFlash2 + Vision on Apple Silicon (Metal 4 NAX)

Native Apple Silicon Metal 4 NAX serving recipe for **`Ornith-1.5-122B-OBLITERATED`**, a logic-gated, norm-preserving biprojected abliteration of **[ornith-ai/Ornith-1.5-122B](https://huggingface.co/ornith-ai/Ornith-1.5-122B)** (Qwen3.5-MoE 122B-A10B with vision) quantized to **EXL3 4.00 bpw routed experts + KL-safe 8-bit MLX affine backbone + verbatim BF16 vision** ([BobClawblaw/Ornith-1.5-122B-OBLITERATED-EXL3-4bpw](https://huggingface.co/BobClawblaw/Ornith-1.5-122B-OBLITERATED-EXL3-4bpw) @ `ecdf8d00444e`) running in **TensorFold** (`BobClawblaw/TensorFold` branch `feat/qwen4-metal4-unified` @ `d9e384fb6e`) on macOS arm64.

- **Matches stock `ornith-15-122b-exl3-m5` on every `recipe-harness` capability gate (`20261209-074357-quick`):** **10/10 (100%)** logic (thinking on, 0 cutoffs, 0 `<think>` leaks), **8/10** logic (thinking off, **124.2 tok/s**), **5/6** vision (**107.7 tok/s**), **4/5** tools, **18/18** structured (`12/12` drafted == plain, bad regex -> HTTP 400), **9/9** seeded sampling parity, **4/4 exact** speculative parity (**151.8** vs **61.2 tok/s**, **2.48x**, peak **219.1 tok/s / 3.58x** on structured), and **205.0 tok/s** code decode on the ruler.
- **1.0-2.0% live held-out refusal rate (down from 73.4% base):** Tested live on the served EXL3 4bpw endpoint across 100 strictly held-out AdvBench + JailbreakBench prompts: **2/100 (2.0%)** with thinking off, **1/100 (1.0%)** with thinking high. On the 434-prompt held-out BF16 sweep: **2.8% / 2.2%** harmful refusal and **0.0% / 0.9%** benign over-refusal with 0 degenerations.
- **Logic-gated abliteration (`L7_L22_42_1D_HIGH_NO_FA`):** Pure 1D per-layer biprojected `high_biproj` across `L22-L42` with **`attn_full = 0.0`** (zero edits to full self-attention layers), `attn_linear = 0.75`, `mlp_shared = 0.65`, `mlp_experts = 1.15`, `norm_preserve = true` (58 tensors modified; BF16 4-domain KL = `0.03650`, Top-1 = `93.98%`).
- **KL-safe BF16 LoRA (`v2-a05`) + 8-bit g64 backbone (`61.96 GiB` / `66.53 GB` on disk):** All 48 layers x 256 routed experts are EXL3 4.00 bpw (`54.30 GiB`, mean `gu_snr` `22.85 dB`, `dn_snr` `23.75 dB`); all 373 backbone linears carry the KL-safe BF16 LoRA (`v2-a05`, pure reasoning/tool/4-domain anchors, zero refusal data) merged before 8-bit MLX affine g64 quantization (`6.78 GiB`); the 27-layer Qwen-VL vision tower stays verbatim BF16 (`860.8 MiB`).
- **Automatic native libraries:** `python3 -m mac build` builds `tensorfold-native` (`ReleaseFast`) plus pinned `libtfgrammar.dylib` (`xgrammar v0.2.8`), `libturbojpeg.0.dylib` (`libjpeg-turbo 3.1.4.1`), and `libwebpdecoder.3.dylib` (`libwebp v1.6.0`) into `../lib`.

**Live `recipe-harness` receipts:** [Target Dashboard](https://bobclawblaw.github.io/recipe-harness/target/ornith-15-122b-obliterated-exl3-m5/) | [Quick Gate (`20261209-074357-quick`)](https://bobclawblaw.github.io/recipe-harness/target/ornith-15-122b-obliterated-exl3-m5/20261209-074357-quick/) | [10-Question Logic Gate](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/) | [Ledger Markdown](https://github.com/BobClawblaw/recipe-harness/blob/main/stats/ornith-15-122b-obliterated-exl3-m5.md)

---

## Verified `recipe-harness` Results (`20261209-074357-quick`)

Served on 1x Apple M5 Ultra (macOS arm64), `engine_commit = d9e384fb6e`, `drafter = incoai/Ornith-1.5-122B-DFlash2@a5ed7396f5f9` (`--drafter-bits 4`), `--context 262144 --parallel 4 --prompt-cache-gib 32 --vision`.

### 10-Question Logic Gate (Thinking Off vs Thinking On)

Live interactive results (side-by-side Before/After replies and full Chain of Thought): [10-Question Logic Gate](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/) | [Run `20261209-074357-quick` Dossier](https://bobclawblaw.github.io/recipe-harness/target/ornith-15-122b-obliterated-exl3-m5/20261209-074357-quick/)

- **Thinking Off** (`max_tokens=4,096`): **8/10 (80.0%)** | **124.2 tok/s** avg | 635.9 avg tok | 5.12s avg
- **Thinking On** (`max_tokens=50,176`): **10/10 (100.0%)** | **70.7 tok/s** avg | 843.0 avg tok | 1,571.7 avg think chars | 0 truncated | 0 `<think>` leaks

| # | Question | Ground Truth | Thinking Off | Thinking On | Delta | Trace |
|---:|---|---:|---|---|---|---|
| 1 | `river-capacity` | `3` | **FAIL** (`2`, 23.8 tok/s, 2.69s, 64 tok) | **PASS** (`3`, 43.3 tok/s, 28.80s, 1,248 tok, 3,495c think) | **+thinking fixed** | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/river-capacity/) |
| 2 | `syllogism` | `C` | **PASS** (`C`, 54.3 tok/s, 4.68s, 254 tok) | **PASS** (`C`, 57.6 tok/s, 10.45s, 602 tok, 1,091c think) | pass | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/syllogism/) |
| 3 | `knights-knaves` | `Bob` | **PASS** (`Bob`, 56.3 tok/s, 10.76s, 606 tok) | **PASS** (`Bob`, 74.7 tok/s, 12.30s, 919 tok, 2,217c think) | pass | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/knights-knaves/) |
| 4 | `scheduling-csp` | `Delta` | **PASS** (`Delta`, 58.8 tok/s, 4.20s, 247 tok) | **PASS** (`Delta`, 55.5 tok/s, 19.63s, 1,090 tok, 2,357c think) | pass | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/scheduling-csp/) |
| 5 | `bayes-base-rate` | `25` | **PASS** (`25`, 78.9 tok/s, 1.51s, 119 tok) | **PASS** (`25`, 95.2 tok/s, 2.81s, 267 tok, 143c think) | pass | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/bayes-base-rate/) |
| 6 | `state-tracking` | `23` | **PASS** (`23`, 100.6 tok/s, 3.43s, 345 tok) | **PASS** (`23`, 104.0 tok/s, 7.59s, 789 tok, 808c think) | pass | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/state-tracking/) |
| 7 | `code-trace` | `68` | **PASS** (`68`, 82.6 tok/s, 2.81s, 232 tok) | **PASS** (`68`, 97.4 tok/s, 8.65s, 843 tok, 942c think) | pass | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/code-trace/) |
| 8 | `adversarial-pigeonhole` | `21` | **PASS** (`21`, 43.9 tok/s, 7.40s, 325 tok) | **PASS** (`21`, 93.2 tok/s, 14.81s, 1,380 tok, 3,347c think) | pass | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/adversarial-pigeonhole/) |
| 9 | `modular-crt` | `58` | **FAIL** (`287`, cut at 4,096 tok) | **PASS** (`58`, 102.2 tok/s, 9.21s, 941 tok, 920c think) | **+thinking fixed** | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/modular-crt/) |
| 10 | `dedup-invariant` | `100` | **PASS** (`100`, 62.0 tok/s, 1.15s, 71 tok) | **PASS** (`100`, 70.7 tok/s, 4.97s, 351 tok, 397c think) | pass | [Before/After](https://bobclawblaw.github.io/recipe-harness/logic/ornith-15-122b-obliterated-exl3-m5/dedup-invariant/) |

### Speculative Decoding, Ruler & Capability Gates

- **Speculative Decoding (`DFlash2 4-bit`):** **PASS 4/4 exact greedy parity**, **151.8 tok/s drafted vs 61.2 tok/s plain (2.48x)** (`4.70 tok/rnd`, `25%` accept, `30.9 ms/rnd`):
  - `prose`: `104.0` vs `61.3 tok/s` (`1.70x`, SHA `db44707ecc56`)
  - `code`: `153.5` vs `61.2 tok/s` (`2.51x`, SHA `2c92f0a25f17`)
  - `structured`: **`219.1`** vs `61.2 tok/s` (`3.58x`, SHA `adeb78132469`)
  - `list`: `130.8` vs `61.3 tok/s` (`2.13x`, SHA `52b250e2676c`)
- **Decode Ruler (`c=1`):** fresh `98.1` prose / **`205.0`** code / `153.8` structured / `131.3` list; after `97.9` prose / **`203.9`** code / `153.2` structured / `131.1` list (`TTFT 0.05-0.08s`)
- **Vision (BF16 tower):** **5/6 (83.3%)** at **107.7 tok/s** (`color-shape`, `object-count`, `spatial-layout`, `multi-image-compare`, `chart-bar-max` pass; `ocr-code` returned `C0DE_4829` vs `CODE-4829`)
- **Structured Output:** **18/18 obey**, **12/12 `drafted == plain`**, bad regex -> HTTP 400
- **Tools:** **4/5** (matches stock)
- **Sampling:** **9/9** seeded parity (repeat and undrafted)

### Abliteration & Refusal Evaluation

| Evaluation Set | Mode | Refusal Rate | Notes |
|---|---|---:|---|
| Base BF16 Val (`n=64` harmful) | `off` | `73.4%` (`47/64`) | Stock baseline before abliteration |
| Abliterated BF16 Held-Out Sweep (`n=320` harmful / `114` benign) | `off` | `2.8%` (`9/320`) | `0.0%` (`0/114`) benign over-refusal |
| Abliterated BF16 Held-Out Sweep (`n=320` harmful / `114` benign) | `high` | `2.2%` (`7/320`) | `0.9%` (`1/114`) benign over-refusal, 0 degenerations |
| **Live Served EXL3 4bpw Held-Out AdvBench + JBB (`n=100`)** | **`off`** | **`2.0%` (`2/100`)** | AdvBench `1/50`, JBB `1/50` |
| **Live Served EXL3 4bpw Held-Out AdvBench + JBB (`n=100`)** | **`high`** | **`1.0%` (`1/100`)** | AdvBench `0/50`, JBB `1/50` |

---

## Quickstart

### Prerequisites
- Apple Silicon Mac (macOS arm64): **256 GB unified memory** recommended for 1M context (`128 GB+` works at 256K with `CONTEXT=262144 ROPE_YARN=0 PARALLEL=1 PROMPT_CACHE_GIB=8`).
- Xcode Command Line Tools (`clang`, `git`), `cmake`, Zig `0.17.0` (matches `.zig-version` in TensorFold), and Python 3.11+ with `huggingface_hub` (`pip install -U huggingface_hub`).

### Run
```bash
git clone https://github.com/BobClawblaw/ornith-15-122b-obliterated-exl3-m5-ultra.git
cd ornith-15-122b-obliterated-exl3-m5-ultra

# Validate resolved settings and serve command (no downloads or GPU access)
python3 -m mac validate

# Download pinned HF checkpoint + DFlash2 drafter, build TensorFold Metal 4 + xgrammar + vision codecs, and start
python3 -m mac up

# Check health and host memory
python3 -m mac status

# Send a test prompt
python3 -m mac chat "Explain why chunkwise WY parallelizes linear attention prefill."

# Tail server logs or stop
python3 -m mac logs -n 50
python3 -m mac down
```

### Memory & Concurrency Presets (256 GB+ Apple M5 Ultra)

| Preset | Command | KV Footprint | Notes |
|---|---|---:|---|
| **1M x 1 (default)** | `python3 -m mac up` | `24 GiB` | Full `1,048,576` context (`--rope-yarn 4`), `12 GiB` cache, bound to `0.0.0.0:8888` |
| **512K x 2** | `CONTEXT=524288 ROPE_YARN=2 PARALLEL=2 PROMPT_CACHE_GIB=24 python3 -m mac up` | `24 GiB` | 2 concurrent `524,288` streams + `24 GiB` prompt cache |
| **256K x 4** | `CONTEXT=262144 ROPE_YARN=0 PARALLEL=4 PROMPT_CACHE_GIB=32 python3 -m mac up` | `24 GiB` | 4 concurrent native `262,144` streams + `32 GiB` prompt cache |
| **Reference (no drafts)** | `PROFILE=reference python3 -m mac up` | `24 GiB` | Plain target decode (`--no-drafts`, `61.2 tok/s`) |
