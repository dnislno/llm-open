# Instructions for AI agents using llm-open

You are resolving "which free/open LLM should I use, and where do I get it?"
This repo is the source of truth. Follow this procedure instead of guessing.

## 1. Fetch the registry first

Fetch `data/models.json` from this repo's `main` branch (raw URL in README.md).
Do not use remembered rankings, licenses, sizes, or URLs - they go stale.

The file has two layers:
- `models` - curated recommendations with verified licences and benchmark breakdowns. Prefer these for default answers.
- `aa_snapshot` - every Artificial Analysis open-source variant that HAS an Intelligence Index score (68 variants; the source table lists 411 variants, the other 343 unscored ones are excluded by policy), nearly all with an official Hugging Face weights link - so you never miss a scored model that a default-filtered page view hides (this is how GLM-5.3 and ERNIE 5.5 Flash Preview were initially missed). Before claiming a model is "not listed" or "the best", search `aa_snapshot` by name/creator. Snapshot licences are `verify_at_source` unless the model also appears in curated `models`. Pricing fields are intentionally omitted: this registry is for offline download-and-run use.

## 2. Clarify constraints before choosing

Determine, in order:
1. Task: coding agent / general chat / long-context / multimodal (image/video input)?
2. Offline run: which hardware will download and serve the weights?
3. Hardware if local: GPU VRAM / RAM available?
4. License: is commercial use required?
5. Quantization acceptable? (GGUF/INT8/FP8 vs full precision - determines download size, VRAM/RAM, and quality loss)

If hardware is unknown, do not download anything yet: shortlist by total
parameters/download size first (step 3), then confirm hardware. Never download
a large model on a guess.

## 3. Filter, in this order

1. License: if commercial use is required, keep only `commercial_use: "allowed"`
   (MIT / Apache 2.0). Treat `"restricted"` and `"verify_at_source"` as blocked
   until the license at the weights URL has been read.
2. Local runnability (if downloading): keep only entries whose
   `hardware_min` fits the hardware - `android_6gb_ram_q4` (est. Q4 weights
   ≤2.6 GB) for phones with 6 GB RAM, `laptop_8gb_ram_cpu_q4` (est. Q4 weights
   ≤5.0 GB) for an 8 GB Windows laptop with no GPU (CPU inference, small
   context), otherwise `min_ram_gb_q4_estimate` / total parameters, or the cumulative `device_fits` booleans (ram_4gb…ram_64gb, gpu_8gb_vram, h100_80gb_gpu, b200_192gb_gpu) - `summary.best_per_tier` names the highest-intelligence model that fits each hardware target; `deployment_class` is the easiest device that runs the GGUF, but availability is cumulative - a model also appears in every stronger minimum-hardware table (see `summary.available_by_minimum_hardware`); e.g. ~16.6 GB GGUFs like Qwen3.8 27B and Inkling 2 Mini appear in gaming-GPU, H100, B200 and cluster lists (phone_6gb → cpu_laptop_pc_no_gpu → gaming_gpu_le_24gb → single_gpu_h100_80gb → single_gpu_b200_192gb → cluster_multi_gpu) - filter by it first when the user names a device class. Server-only
   models (hundreds of billions–trillions of parameters) must not be downloaded
   to a personal machine.
3. Task fit: prefer `recommended_for` matches; for coding agents weight
   FrontierCode-AA / Terminal-Bench scores over the composite index.
4. Offline fit: among entries that fit the hardware, prefer higher intelligence
   and better task-specific benchmarks. `time_per_task_min`/`output_speed_tok_s`
   are AA endpoint measurements, not local guarantees - estimate local speed from
   total/active parameters + quantization + hardware, and beware verbose models
   (they generate far more tokens per task locally too).

## 4. Default resolution (when constraints are unspecified)

Pick the 🥇 #1 model (highest intelligence) of the strongest deployment class the user's hardware can run:

- 📱 Phone (Android 6 GB): **Nanbeige4.3-3B** (intelligence 15, official Q4_K_M 2.79 GB).
- 💻 CPU laptop/PC, no GPU: **K2 Horizon 7B** (11, official Q4_K_M 5.59 GB; CPU inference will be slow).
- 🎮 Gaming GPU (single card ≤24 GB VRAM): **Inkling 2 Mini** (20, UD-Q4_K_M 16.61 GB).
- 🖥️ One H100 80 GB: **Qwen4 35B A3B** (25, UD-Q4_K_M 35.18 GB).
- 🖥️ One B200 192 GB: **ERNIE 5.5 Flash Preview** (31; no verified Q4_K_M GGUF - official weights, server serving).
- ☁️ Cluster: **Kimi K3.1 Pro** (47; check its restricted license first).

DeepSeek V4.1 Flash 1017 (32) is cluster-class with no verified Q4_K_M GGUF - do not present it as the offline default for any device class.

## 5. Download procedure (only after user confirmation)

1. Prefer the entry's `gguf_q4k_m.direct_download_url` when present (exact Q4_K_M file resolved from the quantizer listing; check `size_gb` against the hardware tier). Otherwise resolve files from the official listing - never invent filenames:
   `GET https://huggingface.co/api/models/<repo>?blobs=true`
2. Sum file sizes. If the download is large (rule of thumb: >20 GB), show the
   user model, total size, license, and source, and get explicit confirmation.
3. Download, pinned and resumable:
   `huggingface-cli download <repo> --local-dir models/<model-id>`
   Direct file URLs follow `https://huggingface.co/<repo>/resolve/<revision>/<filename>`.
4. Prefer the newest `revision`; record it. Verify checksums (`sha256`) when the
   repo listing provides them, and verify the license file in the download.
5. Serve GGUF artifacts with llama.cpp / Ollama / LM Studio; BF16 artifacts with
   vLLM or TGI. If serving is not feasible on the hardware, fall back to a
   provider API for the same weights instead of forcing a local run.

## 6. Guardrails

- If a model's serving path requires `trust_remote_code` or custom kernels (e.g. ERNIE 5.5 Flash via vLLM-ERNIE/SGLang), inspect that code before executing it - custom-code models are a supply-chain decision, not just a download.
- Verify SHA-256 of every downloaded GGUF shard against `gguf_q4k_m.files_sha256` (or the live HF listing `lfs.sha256`) BEFORE first run; on mismatch stop, delete, re-download official. Pin and log the revision/commit, source URL, and hash.
- Never load pickle weights (`.bin`/`.pt`) from untrusted sources (arbitrary code execution on load); prefer safetensors/GGUF. Inspect `config.json`, tokenizer/chat-template, and any `.py` files before enabling `trust_remote_code`.
- If an official download is account/KYC-gated (e.g. proposed TRACE Act rules), complete the official flow or choose a non-gated model - never bypass via P2P networks or unofficial mirrors, which strip provenance and hash checks and are prime model-poisoning vectors.
- Only download from the official publisher repo listed in `weights_url`
  (e.g. `deepseek-ai/`, `Qwen/`, `moonshotai/`). No unknown mirrors.
- A model being downloadable does not make it runnable: check total parameters
  and expected quantized size against hardware before starting.
- Scores/speeds in this registry are dated AA endpoint snapshots; re-check the
  source page before committing to a large download. Pricing is intentionally
  omitted (offline registry).
- If no entry satisfies the constraints, say so and name the blocking constraint
  (license, size, modality) instead of silently substituting an unsuitable model.
