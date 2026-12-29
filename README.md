# Pyriscence — a local archive of open-weight models

A personal, cold-storage archive of open model weights in their raw release formats, plus the tools to quantize and run them — built so the capability survives providers disappearing, licenses changing, or repositories being pulled.

**The name.** Pyriscence is the botanical term for seed release triggered by fire. The pitch pine (*Pinus rigida*) holds its seeds in cones sealed shut with resin, sometimes for years, until a fire passes and the heat melts the seal — and the seeds fall on cleared, ash-fed ground at exactly the moment they can take root. If the fire that sweeps this landscape is governments banning open-weight models, or providers pulling them, this archive is the cone: the seeds of working AI, kept sealed against the fire, in raw form, on drives the author owns.

Manifest v1, compiled 2026-11-14; list updated 2026-12-29 (additions and swaps below verified against the Hugging Face / GitHub APIs on that date). Every size below was verified against the Hugging Face / GitHub / PyPI APIs at a pinned revision, except items marked `[E]` (estimate). GB = 10⁹ bytes throughout. Sizes are *canonical sets* — one copy of each weight component at release precision — not naive repo clones (see Traps).

## Why

> Freedom is a machine you own and systems you control.

I don't want to be controlled and limited by the major corporations that increasingly control the world. I want the freedom to run my own machines, keep my privacy, and do things my way without needing anyone's permission.

Free cloud tiers and hosted APIs are runway. They are useful, and I use them — but they can be rate-limited, repriced, or cut off, and depending on them is not sovereignty. Owned local weights are different: a checkpoint on a drive you hold still loads the day the repo comes down, the license page changes, or the provider decides your use case is no longer welcome.

This repository documents the method, the rules, and the exact pull process so another self-hoster can replicate the archive — or lift the parts that fit their own needs and skip the rest.

**What this is not:** a redistribution of weights (no model files live in this repo), a claim that archiving grants any rights beyond each model's own license, or a recommendation to download everything on this list. Start with the Core.

## How this list is organised — importance rings

This list is ordered by **importance to the archive's purpose** — preserving working AI capability — not by size, and not by what fits on anyone's particular hardware. Importance is judged on three questions: does the archive still function without this entry? Is the capability replaceable from another entry? How unique or perishable is the artifact?

- **The Core (~0.7 TB).** The archive works with only this. The enabling layer (engines, converters, runtime, utility models) plus one best-in-role working model for every job: general chat/reasoning, coding, vision, image, video, music, speech. If you build nothing else, build this.
- **Ring 2 — Depth (~1.4 TB).** Second options per job, larger workhorses, and lineage diversity: the fully-open models, the dense anchors in the 70–120B band, the efficiency-frontier flagship, and the full audiovisual bench. An archive with Core + Ring 2 has a credible answer for almost any task and no single lab's disappearance is fatal to any job.
- **Ring 3 — Frontier (~12.3 TB).** The capability ceiling: the giant MoEs and the dense monuments. These are preserved because they are irreplaceable if pulled — not because they are the models anyone reaches for daily. This ring is most of the bytes and the least of the daily value, and the ordering says so on purpose.
- **The Outer Ring (~3.4 TB, not in the totals).** Nice to have: priced, argued, and deliberately left out of the main list — superseded models, duplicate formats, license-compromised entries, and luxuries of scale. Each entry says why it was considered and why it sits outside.

Cumulative: Core ≈ 0.76–0.78 TB · Core + Ring 2 ≈ 2.41–2.44 TB · the full list ≈ 14.7 TB, ≈ 16.2 TB with 10% par2 parity. Storage is deliberately not part of the ordering — how you house the rings is your own problem, and any mirrored pair plus checksums and parity satisfies the archive rules below.

**A note on dense vs. MoE.** The frontier is mostly mixture-of-experts now, and the rings reflect that — but dense models earn specific places here that MoEs cannot fill. A dense checkpoint loads in every inference engine ever shipped, with no custom routing code to rot; it quantizes evenly with stock tooling (MoE expert mixes are exactly where quantization gets fragile); it is what the fine-tune ecosystem builds on; and the only fully-open lineages — weights, training data, and code all public — are dense. That is why the list carries dense anchors at 27B, 32B, 70B, ~119B, ~218B, and 405B alongside the MoE giants.

## Archive rules — and the reasoning for each

1. **Raw release format first.** Archive safetensors as published by the lab. The release format *is* the untaxed format — modern labs ship FP8 or FP4-mix experts as the reference release. No community quants: a quant is a lossy derivative, and an archive should hold the thing derivatives are made from.
2. **No GGUFs — with one ruled exception.** GGUFs are re-makeable from the raw files with the archived [llama.cpp](https://github.com/ggml-org/llama.cpp) toolchain, so they don't earn archive space. The exception is the [ds4](https://github.com/antirez/ds4) fast set (Ring 2): those files are custom imatrix mixes that are *not* re-makeable from raw weights with stock tooling. If a build can't be regenerated, it gets archived; if it can, it doesn't.
3. **Full-repo snapshots, not just shards.** `config.json`, tokenizer, chat template, license, model card, and any custom modeling code the repo ships. Several models (Kimi K3.1 Pro, dots.ocr, ACE-Step, DeepSeek V4.1-Flash) carry code the weights are stranded without. Non-weight files are <0.1 GB per repo — the cheapest insurance in the whole archive.
4. **Pin the revision.** Every repo is pulled at a recorded Hugging Face revision SHA (listed for the LLM tables; captured at pull time for the rest). "The model" is not a stable thing; a revision is.
5. **Canonical weight set only.** Several repos ship the same weights two or three times over in different layouts or formats. The archive counts — and pulls — one copy of each component, at release precision. This one rule avoided ~1.6 TB of pure duplication in the original manifest (see Traps).
6. **Gated and perishable access first.** Pull order is locked: gated repos before public ones, before literally anything else. A license click-through accepted today can be tightened or revoked tomorrow; public Apache/MIT repos are not going anywhere as fast. For manual-gate models, securing the access comes first even before storage for the bytes exists — approval latency is not in your control.
7. **Integrity at pull time.** A sha256 manifest is generated per model when it is pulled, and verified after any copy. A single copy on a single drive is a cache, not an archive — the archive target is a mirrored pair, plus parity (rule 8).
8. **par2 parity at 10%, per model.** Generated at pull time with [par2cmdline](https://github.com/Parchive/par2cmdline). Checksums *detect* bit-rot; 10% parity can *repair* up to ~10% slice damage without a second copy being online.
9. **Out of scope for v1:** fine-tuning datasets and LoRA/adapter collections. They may belong in a v2; v1 is base capability, kept deliberately finite.

## How the manifest was built and verified

Four verification passes, all against primary APIs — not blog posts, not `usedStorage` fields, not other people's size claims:

1. **Hugging Face API tree sums.** For each repo, list the file tree at the pinned revision and sum the actual file sizes. This is the only number trusted, because repo-level storage figures count every ref and version in the repo, not the download you are about to make.
2. **Canonical-set de-duplication.** Inspect the tree for duplicated weight sets (alternate layouts, duplicate formats, single-file copies of a diffusers tree) and count each component once. Record the excluded paths — they become the `--exclude` patterns in the pull commands.
3. **License and gate check per repo.** Record the license as shipped, and whether access is public, click-through gated, or manual-approval gated. Gated status determines pull order (rule 6).
4. **Runtime cross-check** (GitHub / PyPI / vendor driver matrices) for the tools and offline-runtime layer — including which driver branch is the *last* one to support older GPU architectures, because a doomsday archive that can't drive its own hardware is a paperweight.

Corrections this process caught, as a sample of why step 1 matters:

- One frontier model's widely-posted "~429 GB int4" size is not an official release at all — the lab ships BF16 and FP8; the int4 figure traces to a vendor re-quant.
- DeepSeek V4 Flash verified at **159.64 GB**, not the ~167 GB figure in circulation.
- Llama 4 Maverick verified at **803.20 GB** by scripted tree sum. An earlier ~830 GB figure was a hand-count error, and the API's 1,004 GB storage number counts all refs repo-wide.
- Two Mistral releases (Small 4, Devstral Small 2) looked twice their real size: each repo ships the same weights in both consolidated and sharded layouts. Canonical sets: 120.93 GB and 25.80 GB, not 241.85 and 51.59.

### Traps — why the manifest counts canonical sets, not repo clones

| Repo pattern | Naive clone | Canonical set |
|---|---:|---:|
| gpt-oss (weights shipped 3×: root + `original/` + `metal/`) | ~237 GB for the pair | 79.01 GB |
| `openai/whisper-large-v3` (duplicate formats) | 31.7 GB repo | 3.09 GB (fp16 safetensors) |
| SDXL Base 1.0 (incl. ~13 GB ONNX) | ~64 GB repo | 6.94 GB (one file) |
| SD 3.5 Large | 71.56 GB repo | 27.62 GB |
| FLUX.1 repos | ~58 GB each | ~34 GB each |
| MiniMax-M3 (repo storage = 2× its weights) | ~1,708 GB storage | 854.17 GB |
| Mistral Small 4 / Devstral Small 2 (consolidated + sharded) | 241.85 / 51.59 GB | 120.93 / 25.80 GB |

## The Core — models (~690 GB)

One best-in-role working model per job, chosen for capability, license, and how widely the ecosystem supports it.

### Language, reasoning, and code

| Model | Repo | License | GB | Revision | Why this was chosen |
|---|---|---|---:|---|---|
| Qwen3.8-27B | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Apache-2.0 | 55.56 | `37561816e66b` | The current-generation dense flagship: the general model current and near-future tooling will target, in an architecture every engine runs. The Core's default brain. |
| Qwen3.6-35B-A3B | [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) | Apache-2.0 | 71.90 | `345d467b117d` | The MoE workhorse: 35B-class capability at ~3B active parameters — the best capability-per-watt in the working set, and the Core's second, complementary general model. |
| Qwen4-35B-A3B | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Apache-2.0 | 113.65 | `c93e56b88723` | The new-generation MoE workhorse: Qwen's current 35B-class line at ~3B active parameters, Apache-2.0, with engine support already landed (vLLM, SGLang). It joins the previous generation rather than replacing it — generational depth in the Core's most-used slot. Official NVIDIA NVFP4/FP4 builds exist for serving; under rule 1 they are derivatives, not archive entries. |
| Qwen3.5-9B | [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) | Apache-2.0 | 19.31 | `c20223623576` | The small dense that runs anywhere, down to a modest laptop. Utility brain, triage, and the model that is never too big to load. |
| Jackrong tuned 9B | [Jackrong/DeepSeek-V4-Pro-Qwen3.5-9B](https://huggingface.co/Jackrong/DeepSeek-V4-Pro-Qwen3.5-9B) | Apache-2.0 | 19.31 | `7d7edca1b1e8` | A community distillation of a frontier teacher into 9B — outsized reasoning for its size, and exactly the kind of one-author artifact that disappears without an archive. |
| gpt-oss-20b | [openai/gpt-oss-20b](https://huggingface.co/openai/gpt-oss-20b) | Apache-2.0 | 13.76 | `6cee5e81ee83` | OpenAI's open-weights entry in its native MXFP4: small, permissive, and a lineage otherwise absent from the small end. |
| Qwen3-Coder-30B-A3B | [Qwen/Qwen3-Coder-30B-A3B-Instruct](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct) | Apache-2.0 | 61.06 | `b2cff646eb4b` | The primary coder: the strongest open code model at working scale. |
| Qwen2.5-Coder-32B | [Qwen/Qwen2.5-Coder-32B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-32B-Instruct) | Apache-2.0 | 65.53 | `381fc969f78e` | The dense coder anchor: the checkpoint the coding fine-tune ecosystem was built against, loadable in any engine with no routing layer. Insurance for the archive's most-used job. |
| Devstral-Small-2-24B | [mistralai/Devstral-Small-2-24B-Instruct-2512](https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512) | Apache-2.0 | 25.80 | `55c5b41e98c2` | Mistral's agentic dense coder: a second, independent lineage for the coding job, tuned for tool-using work, in a compact release set. |

### Vision and document ingestion

| Model | Repo | License | GB | Why this was chosen |
|---|---|---|---:|---|
| Qwen3-VL-32B-Instruct | [Qwen/Qwen3-VL-32B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-32B-Instruct) | Apache-2.0 | 66.71 | The archive's eyes: image and document understanding at working scale — screenshots, scans, diagrams, photos. |
| dots.ocr | [dots-studio/dots.ocr](https://huggingface.co/dots-studio/dots.ocr) | MIT | 6.08 | Dedicated document OCR that does one job extremely well; the difference between an image of text and usable text. Tiny at the price. |
| Granite Docling v2 2B | [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | Apache-2.0 | 5.37 | IBM's document-conversion model: pages in, structured markup out, tables and layout intact. A second, independent document-ingestion lineage next to dots.ocr, under Apache-2.0. |
| Molmo3-8B | [allenai/Molmo3-8B](https://huggingface.co/allenai/Molmo3-8B) | Apache-2.0 | 34.78 | AllenAI's vision model from the fully-open OLMo lineage — the auditable-provenance argument, for eyes. Shipped in F32, so it costs double the bytes its size class suggests; the raw release form is the archive copy regardless. |
| Mistral Multimodal Embed 1B | [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | Apache-2.0 | 2.48 | Embeddings across text and image in one space: search a document corpus by picture, or a photo library by words. Retrieval is what makes an archive usable, and this is the multimodal half of it. |

### Audiovisual generation

| Model | Repo | License / access | GB | Why this was chosen |
|---|---|---|---:|---|
| FLUX.1-schnell | [black-forest-labs/FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell) | Apache-2.0, gated | 33.72 | Fast, permissively-licensed image generation — the everyday image model. |
| SDXL Base 1.0 | [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | OpenRAIL++, public | 6.94 | The ecosystem anchor: a decade of tooling, fine-tunes, and workflows assumes this checkpoint exists. Costs almost nothing to keep. |
| LTX-2.5 | [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | LTX-2 Community, gated | 71.38 | The current video-generation flagship on this list — the one video model the Core cannot be without. |
| ACE-Step 1.5 | [ACE-Music/Ace-Step1.5](https://huggingface.co/ACE-Music/Ace-Step1.5) | MIT | 10.03 | Music generation under a fully permissive license, at a tenth of a percent of the archive's size. |
| Parakeet TDT 0.6B v3 | [nvidia/parakeet-tdt-0.6b-v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | CC-BY-4.0 | 2.51 | Very fast speech-to-text; a second ASR lineage alongside Whisper (in the enabling layer), because transcription is infrastructure. |
| Cohere Transcribe 2.0 | [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | Apache-2.0 | 4.29 | A third speech-to-text lineage, and the only one of the three under plain Apache-2.0. Transcription is infrastructure; infrastructure gets redundancy. |
| pyannote diarization chain | [pyannote/speaker-diarization-3.1](https://huggingface.co/pyannote/speaker-diarization-3.1) + [pyannote/segmentation-3.0](https://huggingface.co/pyannote/segmentation-3.0) + [pyannote/wespeaker-voxceleb-resnet34-LM](https://huggingface.co/pyannote/wespeaker-voxceleb-resnet34-LM) | MIT / CC-BY, gated | 0.03 | Who-spoke-when diarization. Nothing else on the list does this job, and it costs 30 MB. |

## The Core — enabling layer: tools, runtime, utility models (~65–90 GB [E])

Weights without a way to run them are half an archive. This layer is part of the Core, and its verified source spine is only ~2.5 GB; the range comes from the offline-runtime items, which are the most doomsday-grade entries here — an exported container image that ran the day it was saved runs the day it's loaded, with no dependency-solving required.

**Quantization / conversion toolchain (source, ~1.1 GB)**

- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT) — *why:* the universal solvent. Converts raw checkpoints to GGUF, quantizes them, and runs almost anything, including on CPU. Every derivative build you will ever need starts here.
- [huggingface/transformers](https://github.com/huggingface/transformers) (Apache-2.0) — *why:* the reference implementation library and host for the custom modeling code several archived repos ship; without it those weights are stranded.
- [safetensors/safetensors](https://github.com/safetensors/safetensors) (Apache-2.0) — *why:* the library for the archive's own file format. Three megabytes, completely load-bearing.
- [vllm-project/llm-compressor](https://github.com/vllm-project/llm-compressor) (Apache-2.0) — *why:* make your own FP8/GPTQ/AWQ builds when a lab didn't ship the precision you need.

**Inference engines (source, ~1.3 GB)**

- [JustVugg/colibri](https://github.com/JustVugg/colibri) — *why:* streams raw giant checkpoints from disk, a few GB of experts at a time. It is how Ring 3 MoEs run at all on modest hardware, slowly but genuinely.
- [wici-ai/inferssd](https://github.com/wici-ai/inferssd) — *why:* a second, independent SSD-backed inference path to the same problem Colibri solves. One engine is a dependency; two are a capability.
- [antirez/ds4](https://github.com/antirez/ds4) — *why:* the fast resident path for DeepSeek V4-class models on unified-memory hardware; the engine the Ring 2 GGUF exception set exists for.
- [ollama/ollama](https://github.com/ollama/ollama) — *why:* the simplest local-serving interface ever shipped, and the one most third-party tooling assumes.
- [vllm-project/vllm](https://github.com/vllm-project/vllm) — *why:* production-grade serving — the throughput engine when a model has to serve real workloads, not demos.
- [sgl-project/sglang](https://github.com/sgl-project/sglang) — *why:* fast serving with structured generation, particularly strong on MoE models. A second production path, again on purpose.
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) — *why:* the workspace the entire open AV ecosystem plugs into; the AV slate is a pile of weights without it.
- [ffmpeg static builds](https://johnvansickle.com/ffmpeg/) — *why:* all audio/video plumbing — muxing, extraction, conversion — that every AV workflow quietly depends on.

**Mirror tooling (<0.1 GB)**

- [huggingface/huggingface_hub](https://github.com/huggingface/huggingface_hub) — *why:* the `hf` CLI is the pull tool the whole runbook is written against; see the [CLI guide](https://huggingface.co/docs/huggingface_hub/en/guides/cli).
- [git-lfs](https://github.com/git-lfs/git-lfs) · [aria2](https://github.com/aria2/aria2) — *why:* fallback large-file transport for when the primary path fails mid-terabyte.

**Offline runtime layer — [E] ~20–27 GB, plus exported Docker images**

- Python source + standalone builds (~0.1 GB [E]) — *why:* the language everything above is written in, installable with no network.
- PyTorch CUDA wheel sets ×2 (~6–7 GB, verified wheel math) — *why:* one CUDA 12.x set for Pascal/Volta hardware and one 13.x set for Blackwell; GPU generations do not share wheels, and an archive meant to outlive hardware fashion carries both.
- CUDA toolkit / driver pins (~8–9 GB [E]) — *why:* the CUDA 12.9 toolkit + R580 driver branch is the **last** branch supporting Pascal (sm_61) and Volta (sm_70) — CUDA 13 dropped them — plus a 13.x toolkit for current hardware. Driver branches are exactly the kind of thing vendors quietly stop serving.
- A general pip wheelhouse for offline `pip install --no-index` (5–10 GB [E]) — *why:* dependency resolution is the first thing that breaks offline; a wheelhouse removes the resolver from the critical path.
- Exported Docker images (`docker save`) for the engines above (30–50 GB [E]) — *why:* the strongest form of the runtime: a frozen, known-working stack, loadable as-is years later.

**Utility models — 7.98 GB verified**

| Model | Repo | License | GB | Why this was chosen |
|---|---|---|---:|---|
| bge-m3 (embeddings) | [BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3) | MIT | 2.27 | Turns your own documents into a searchable corpus — retrieval is what makes a local archive of *anything* usable, models included. |
| bge-reranker-v2-m3 | [BAAI/bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3) | Apache-2.0 | 2.27 | The second stage that turns embedding search from approximate to good. A large quality jump for 2 GB. |
| whisper-large-v3 (fp16 safetensors only) | [openai/whisper-large-v3](https://huggingface.co/openai/whisper-large-v3) | Apache-2.0 | 3.09 | The reference speech-to-text model; the format and behavior a decade of tooling assumes. |
| Kokoro-82M (TTS) | [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | Apache-2.0 | 0.35 | Human-grade text-to-speech at 350 MB. Speech out is as much infrastructure as speech in. |

**Also pack — negligible size, easy to forget**

- An OS installer image (a current LTS ISO, ~6 GB) — *why:* the machine itself has to be rebuildable before any model matters.
- Your own agent/automation source and configs, and your evaluation material — *why:* weights without a way to drive or grade them are half an archive.
- This manifest, the sha256 files, the par2 files, and a licenses folder with a copy of every model's license as pulled — *why:* licenses and checksums are the archive's provenance; lose them and you hold bytes you can neither verify nor justify.

## Ring 2 — Depth (1,655.75 GB; 1,643.88 GB with the Wan dedup)

Second options per job, larger workhorses, and deliberate lineage diversity.

### Language and reasoning

| Model | Repo | License | GB | Revision | Why this was chosen |
|---|---|---|---:|---|---|
| DeepSeek V4 Flash | [deepseek-ai/DeepSeek-V4-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash) | MIT | 159.64 | `60d8d70770c6` | The efficiency frontier: a 284B-class MoE in a 160 GB native release (FP4 experts + FP8). The largest model on this list that is genuinely cheap to serve — the bridge between the working set and the frontier. |
| MiniMax-M3.1-Flash | [MiniMaxAI/MiniMax-M3.1-Flash](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash) | minimax-community | 252.42 | `ce7f4df87d2e` | The Flash sibling of Ring 3's MiniMax M3: a 220B-class sparse MoE in a 252 GB FP8-class release set — frontier-lineage capability at depth-ring size. The license is MiniMax's community terms, flagged; the size-to-capability ratio earns the place. |
| Qwen3.6-27B | [Qwen/Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B) | Apache-2.0 | 55.56 | `8f33b98937c6` | The previous-generation dense flagship, kept for generational depth: when a newer line breaks or changes behavior, the archive holds the generation before it. |
| GLM-4.7-Flash | [zai-org/GLM-4.7-Flash](https://huggingface.co/zai-org/GLM-4.7-Flash) | MIT | 62.44 | `7dd20894a642` | Zhipu's fast MoE at working scale: a second lab's engineering in the Core's size band, under MIT. Diversity is a feature, not redundancy. |
| gpt-oss-120b | [openai/gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b) | Apache-2.0 | 65.25 | `b5c939de8f75` | The big sibling of the Core's 20b: OpenAI's open line at near-frontier working scale, same permissive license. |
| Gemma 4 31B (it) | [google/gemma-4-31B-it](https://huggingface.co/google/gemma-4-31B-it) | Apache-2.0 | 62.55 | `842da3794eaa` | Google's dense flagship — a whole lineage the Core otherwise lacks, multimodal, and notable for shipping under Apache-2.0 rather than a custom license this generation. |
| OLMo 3.1 32B Instruct | [allenai/Olmo-3.1-32B-Instruct](https://huggingface.co/allenai/Olmo-3.1-32B-Instruct) | Apache-2.0 | 64.47 | `ac0587e4a774` | The auditable one: weights, training data, and training code all public. The only entry whose full provenance can be checked — and in principle rebuilt — end to end. |
| Apertus v1.5 70B | [swiss-ai/Apertus-v1.5-70B](https://huggingface.co/swiss-ai/Apertus-v1.5-70B) | Apache-2.0, gated-auto | 144.60 | `b212ebf8758b` | Fully open (data + code, like OLMo) at usable 70B scale, built as a public-interest sovereign model with very broad language coverage. The fully-open argument at capability scale. |
| Llama 3.3 70B Instruct | [meta-llama/Llama-3.3-70B-Instruct](https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct) | Llama 3.3, manual gate | 141.11 | `6f6073b42301` | The ecosystem anchor (the SDXL argument, for LLMs): the last dense Llama generation, and the checkpoint the largest fine-tune and tooling ecosystem in open models was built against. |
| Mistral Small 4 119B | [mistralai/Mistral-Small-4-119B-2603](https://huggingface.co/mistralai/Mistral-Small-4-119B-2603) | Apache-2.0 | 120.93 | `a11f36bebf70` | The largest permissively-licensed dense model under the frontier monuments — proof Mistral's dense line scaled instead of dying. Canonical set is one of the repo's two identical layouts (see Traps); its byte count implies an 8-bit-class release set for a 119B-named model, worth confirming against the model card. |

### Audiovisual depth

| Model | Repo | License / access | GB | Why this was chosen |
|---|---|---|---:|---|
| FLUX.1-dev | [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev) | Non-Commercial, gated | 33.74 | The quality reference for open image generation; the Core's schnell is the fast sibling, this is the good one. Its non-commercial license is flagged, and it earns its place on quality despite it. |
| SD 3.5 Large | [stabilityai/stable-diffusion-3.5-large](https://huggingface.co/stabilityai/stable-diffusion-3.5-large) | Stability Community, gated | 27.62 | Stability's flagship: a different lineage and aesthetic from FLUX, with strong prompt adherence. Image generation with one vendor is a dependency, not a capability. |
| Qwen-Image | [Qwen/Qwen-Image](https://huggingface.co/Qwen/Qwen-Image) | Apache-2.0, public | 57.70 | Best-in-class open text rendering *inside* images — lettering, signage, documents — the thing diffusion models historically cannot do. |
| Wan2.2-T2V-A14B | [Wan-AI/Wan2.2-T2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) | Apache-2.0 | 126.18 | Open video generation at scale, text-to-video. The heavyweight second video family alongside the Core's LTX. |
| Wan2.2-I2V-A14B | [Wan-AI/Wan2.2-I2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B) | Apache-2.0 | 126.18 | The image-to-video sibling: animating a still is a different job from generating from text. The two Wan repos share an identical umT5-XXL encoder + VAE (11.87 GB) — store it once. |
| HunyuanVideo (complete) | [tencent/HunyuanVideo](https://huggingface.co/tencent/HunyuanVideo) | Tencent Community | 45.09 | A third video lineage (Tencent), and the completeness trap made visible: the repo alone is DiT + VAE only (26.63 GB); the counted set adds its required text encoders — [xtuner/llava-llama-3-8b-v1_1-transformers](https://huggingface.co/xtuner/llava-llama-3-8b-v1_1-transformers) (16.75 GB) and [openai/clip-vit-large-patch14](https://huggingface.co/openai/clip-vit-large-patch14) (1.71 GB, canonical safetensors only). |
| MusicGen Large | [facebook/musicgen-large](https://huggingface.co/facebook/musicgen-large) | CC-BY-NC-4.0 (non-commercial weights) | 13.96 | Meta's music model: a second, independent music lineage next to the Core's ACE-Step. Non-commercial weights, flagged. |
| Stable Audio Open 1.0 | [stabilityai/stable-audio-open-1.0](https://huggingface.co/stabilityai/stable-audio-open-1.0) | Stability Community, gated | 4.85 | Sound beyond music — effects, ambience, textures. A job neither music model covers, for under 5 GB. |

### The ds4 exception set (91.46 GB)

Repo: [antirez/deepseek-v4-gguf](https://huggingface.co/antirez/deepseek-v4-gguf), revision `f71f23d552d664e523b422157b2befbf74040380`. The full repo is ~4,273.6 GB of variants — archive **only** these three files:

| File | GB | Why this was chosen |
|---|---:|---|
| `DeepSeek-V4-Flash-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-chat-v2-imatrix.gguf` | 86.72 | The fast lane for V4 Flash on unified-memory hardware (IQ2 at 15–39 tok/s class, vs ~1–2 tok/s streaming the raw checkpoint). It exists in the archive because this imatrix build cannot be re-made from the raw weights with stock tooling — the one exception to the no-GGUF rule. |
| `DeepSeek-V4-Flash-MTP-Q4K-Q8_0-F32.gguf` | 3.81 | The multi-token-prediction head: the speed multiplier for the build above; useless to archive the engine's weights without it. |
| `DeepSeek-V4-Flash-Vision-Encoder.gguf` | 0.93 | The vision encoder completes the model's shipped capability set for under a gigabyte. |

Not taken: the Q4K-experts build (164.63 GB), the MXFP4 build (155.98 GB), and all V4 Pro GGUFs — taxed copies of models already archived raw.

## Ring 3 — Frontier (12,271.77 GB)

The capability ceiling. Archived because it is irreplaceable if pulled, in full knowledge that it is the least-used part of the list.

### Frontier MoEs

| Model | Repo | License | Format | GB | Revision | Why this was chosen |
|---|---|---|---|---:|---|---|
| GLM-5.2 | [zai-org/GLM-5.2](https://huggingface.co/zai-org/GLM-5.2) | MIT | BF16 | 1,506.69 | `cf457fa734ab` | The most permissively-licensed frontier giant: a 744B-class MoE under plain MIT. If only one frontier MoE survived scrutiny, its license argues for this one. (Its widely-posted "~429 GB int4" is a vendor re-quant, not an official release.) |
| Kimi K3.1 Pro | [moonshotai/Kimi-K3.1-Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) | kimi-k3.1-pro | FP4-class experts + BF16 | 1,561.29 | `c51ef0766d2c` | Moonshot's frontier entry, current generation: an independent Chinese-lab lineage with its own architecture and custom code — diversity at the very top of the capability range. Replaces Kimi K3, which it supersedes. |
| Muse Spark Open | [meta-models/Muse-Spark-Open-816B-A42B](https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B) | muse-model-license, manual gate | BF16 | 1,644.33 | `4c0e167c8b7a` | Meta's open frontier release at 816B class — the largest single entry on the list, and a manual-gate model, which under rule 6 makes its access the most perishable thing here. |
| Mistral-Large-4-1T-A52B | [mistralai/Mistral-Large-4-1T-A52B](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B) | LICENSE in repo | FP8 | 1,060.55 | `af26e7869af6` | Europe's frontier: a ~1T-class MoE from the lab that kept open weights credible in the West. A geopolitical diversity pick as much as a capability one. |
| DeepSeek V4 Pro | [deepseek-ai/DeepSeek-V4-Pro](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro) | MIT | FP4 experts + FP8 | 864.72 | `b5968e9190ef` | The flagship of the reference open-MoE lineage — the family that reset the field's cost expectations. The archive's frontier section is incomplete without DeepSeek's best. |
| DeepSeek V4.1-Flash-1214 | [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | MIT | FP4 experts + FP8 | 510.30 | `1589ebaad349` | The V4 architecture scaled toward the frontier in its Flash form: the middle path between the Ring 2 Flash and the Pro, from the family's newest revision line. Dated snapshots supersede — this replaces the -1017 snapshot at the same size. |
| Nemotron 3 Ultra 550B | [nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-BF16) | OpenMDW-1.1 | BF16 | 1,121.06 | `77df655d5e9f8` | NVIDIA's flagship open model: the hardware vendor's own frontier entry, under its open-data license. A US-lab lineage none of the others replicate. |
| Qwen3-235B-A22B | [Qwen/Qwen3-235B-A22B](https://huggingface.co/Qwen/Qwen3-235B-A22B) | Apache-2.0 | BF16 | 470.19 | `8efa61729e24` | The most widely deployed big MoE of its generation — the baseline a generation of tooling, benchmarks, and fine-tunes was calibrated against. |
| Llama 4 Maverick | [meta-llama/Llama-4-Maverick-17B-128E-Instruct](https://huggingface.co/meta-llama/Llama-4-Maverick-17B-128E-Instruct) | Llama 4 Community | BF16 | 803.20 | `73d14711bcc7` | Meta's Llama-4 flagship MoE, natively multimodal. Whatever one thinks of the license gate in front of it, the Llama line is historically central and its frontier entry belongs in a capability archive. |
| MiniMax M3 | [MiniMaxAI/MiniMax-M3](https://huggingface.co/MiniMaxAI/MiniMax-M3) | MiniMax Community | BF16 | 854.17 | `d95e30cb912f` | MiniMax's flagship: another fully independent frontier lineage. At this ring, each additional lab is a separate bet against a separate disappearance. |
| Ergo | [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | amazon-ergo-open-weight-license | FP4-class experts + BF16 | 626.06 | `6c3135eb42c8` | Amazon's frontier entry: a 1.1T-class MoE from a lab with no other seat on this list. The license is custom, not Apache, and is flagged as such; the lineage diversity at frontier scale earns the place anyway. |

### Frontier dense

| Model | Repo | License | GB | Revision | Why this was chosen |
|---|---|---|---:|---|---|
| Llama 3.1 405B Instruct | [meta-llama/Llama-3.1-405B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-405B-Instruct) | Llama 3.1, manual gate | 811.71 | `be673f326cab` | The dense monument: the largest dense open release ever made, and likely the high-water mark of the dense era. It loads anywhere, quantizes evenly, and anchors the dense argument at frontier scale. |
| Command A+ (05-2026, BF16) | [CohereLabs/command-a-plus-05-2026-bf16](https://huggingface.co/CohereLabs/command-a-plus-05-2026-bf16) | Apache-2.0, public | 437.50 | `5fb6fde5fd12` | A ~218B-class dense flagship from Cohere — an enterprise/RAG-shaped lineage nothing else here replicates — and this generation it ships under Apache-2.0 where its predecessor was non-commercial. The second dense monument, at half the first one's size. |

## The Outer Ring — nice to have (~3,449 GB, not in the totals)

Priced and argued, then left outside on purpose. Any of these can be promoted by the same verification pass that built the main list; none is required for the archive to be complete.

| Candidate | Size | Why it was considered — and why it sits outside |
|---|---:|---|
| [meta-llama/Llama-3.1-405B](https://huggingface.co/meta-llama/Llama-3.1-405B) (base) | 811.71 GB | The true fine-tune substrate for the dense monument. Outside because the Instruct covers present use, and doubling the monument's cost waits on a fine-tuning program (a v2 datasets decision) actually existing. |
| [tencent/HunyuanVideo-PromptRewrite](https://huggingface.co/tencent/HunyuanVideo-PromptRewrite) | 779.15 GB | An official companion model for HunyuanVideo prompt rewriting. Outside because 779 GB for a prompt helper fails every importance test on this page. |
| [Qwen/Qwen3-VL-235B-A22B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-235B-A22B-Instruct) | 471.34 GB | The vision flagship, for completeness of the Qwen line. Outside because the Core's 32B covers the vision job; this is scale luxury. |
| Qwen3-235B FP8 repo (alongside BF16) | 238.98 GB | The official compressed variant, for serving convenience. Outside by rule 1: the BF16 is the archive copy; precisions are derivable. |
| [mistralai/Mistral-Large-Instruct-2411](https://huggingface.co/mistralai/Mistral-Large-Instruct-2411) | ~245 GB canonical (repo ships ~490 GB of safetensors, double-laid-out) | The last big Mistral dense (123B) before the family went MoE — historically real. Outside because its research license sits badly in an archive whose point is not needing permission. |
| [mistralai/Mistral-Medium-3.5-128B](https://huggingface.co/mistralai/Mistral-Medium-3.5-128B) | ~133.6 GB canonical (repo 267.21, double-shipped) | A current dense Mistral mid. Outside on the same license problem, plus overlap with Small 4's slot. |
| [tiiuae/Falcon-H1-34B-Instruct](https://huggingface.co/tiiuae/Falcon-H1-34B-Instruct) | 67.29 GB | Architectural diversity — the only hybrid Mamba/attention entry surveyed. Outside because a hybrid is not the pure-dense insurance the main list buys, and its license is custom. Diversity for its own sake is how archives bloat. |
| Legacy LTX-Video 13B set | 49.31 GB | The predecessor of the Core's LTX-2.5, for lineage completeness. Outside because it is superseded; history is the one thing an archive is allowed to skip. |
| ACE-Step XL DiT | 19.95 GB | A larger music DiT for the Core's ACE-Step. Outside because the base model covers the job; this is quality headroom, not a new capability. |
| DSpark support module (in the ds4 repo) | 5.99 GB | An optional add-on near the Ring 2 exception set. Outside because the fast set runs without it. |
| [Systran/faster-whisper-large-v3](https://huggingface.co/Systran/faster-whisper-large-v3) | 3.09 GB | Whisper in CTranslate2 format, ready to run. Outside because it is a re-derivable conversion of a model already archived in reference form. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | 63.29 GB | Mistral 5's working-scale MoE (95B class, ~7B active), with engine support already landed — Ollama imports it, colibri runs it down to a V100. Outside for now because it is a Preview under a custom license; a GA release under better terms promotes it. |
| [tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | 440.53 GB | Tencent's efficiency-frontier MoE (220B including a 64B Engram embedding table, 12B active), a challenger to the Ring 2 DeepSeek V4 Flash slot; an official INT4 build exists at 215.39 GB. Outside pending a canonical-set call on the Engram component and a read of the tencent-hy license against the archive's purpose. |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | 63.16 GB | NVIDIA's agentic-coding MoE, post-trained specifically for coding agents — a direct challenger to the Core's Qwen3-Coder on role. Outside because its OpenMDW-1.1 license is weaker than the incumbent's Apache-2.0 and the job is already covered twice. |
| [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) | 8.23 GB | A looped/recurrent 4B — a genuinely novel architecture, the kind of experiment that either dies quietly or becomes a lineage. Outside because engine support is still an unmerged vLLM PR; an archive entry nothing can run yet is a bet, and this ring is where bets wait. The GGUF/NVFP4 sibling repos are derivatives, not entries. |
| [ibm-granite/granite-switch-4.2-preview](https://huggingface.co/ibm-granite/granite-switch-4.2-preview) | 19.15 GB | A modular checkpoint — base model, safety adapter, and classification probes in one set, Apache-2.0. Outside because it is a preview; a GA release promotes it to a utility-layer candidate. |
| [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b) | 18.06 GB | Black Forest Labs' 9B entry beyond the FLUX line. Outside because CC-BY-NC-4.0 is a non-commercial license, and this archive's point is not needing permission. |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | 10.77 GB | Google's realtime music-generation model, CC-BY-4.0. The canonical set is the safetensors checkpoint (9.47 GB) plus its required spectrostream and MusicCoCa tflite resources; the .mlxfn files in the repo are Apple MLX conversions and stay out under rule 1. Outside because realtime generation is a niche the Core's music models don't cover but also don't need to — yet. |

## Totals by ring

| Ring | GB |
|---|---:|
| Core — models | 690.20 |
| Core — enabling layer (tools, runtime, utility) | ~65–90 [E] |
| Ring 2 — Depth | 1,655.75 (1,643.88 with the Wan dedup) |
| Ring 3 — Frontier | 12,271.77 |
| **Full list** | **~14,683–14,708 ≈ 14.7 TB** |
| par2 recovery files at 10% | ~1,468–1,471 |
| **Full list with parity** | **~16,151–16,178 ≈ 16.2 TB** |
| Outer Ring (not counted) | ~3,449 |

## The pull process — a reproducible runbook

Conventions: `$ARCHIVE` is wherever your archive lives. Model directories are named `<org>-<name>` under `$ARCHIVE/models/`; checksums live in `$ARCHIVE/checksums/`; parity sets in `$ARCHIVE/parity/`. Nothing below needs these exact paths — it needs *consistent* ones.

### Step 0 — Prerequisites

```bash
pip install -U "huggingface_hub[cli]"   # provides the `hf` command
# plus, from your package manager: par2 (par2cmdline), git, git-lfs, aria2
hf auth login                            # your own Hugging Face account
mkdir -p "$ARCHIVE"/{models,checksums,parity,licenses}
```

### Step 1 — Accept every gate first

Before downloading a single byte, log in to Hugging Face and accept the license on every gated repo you intend to pull. Click-through gates in this list:

- [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)
- [black-forest-labs/FLUX.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev)
- [black-forest-labs/FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell)
- [stabilityai/stable-diffusion-3.5-large](https://huggingface.co/stabilityai/stable-diffusion-3.5-large)
- [stabilityai/stable-audio-open-1.0](https://huggingface.co/stabilityai/stable-audio-open-1.0)
- [pyannote/speaker-diarization-3.1](https://huggingface.co/pyannote/speaker-diarization-3.1) and [pyannote/segmentation-3.0](https://huggingface.co/pyannote/segmentation-3.0)
- [swiss-ai/Apertus-v1.5-70B](https://huggingface.co/swiss-ai/Apertus-v1.5-70B)

Manual-approval gates (form + a human at the other end) are separate: Muse Spark Open, both big Llamas (3.1 405B, 3.3 70B), and Llama 4 Maverick. Apply early; approval latency is not in your control. One caution from building this list: Maverick's gate is a license form asking for personal details. Decide for yourself whether that trade is worth it — I carved it out of my own gated batch and left it to be handled (or not) separately, and the list stands without it being pulled first.

Save a copy of each accepted license into `$ARCHIVE/licenses/`.

### Step 2 — Record the pin before you pull

For every repo, write down repo ID, revision SHA, license, and the canonical file selection (which paths count, which are duplicates to exclude) *before* downloading. The LLM tables above are that record for this list. For AV and utility repos, capture the revision the CLI reports at pull time into the same record.

If you're building your own list, generate the record from the API tree, not from the repo web page:

```bash
# File tree + sizes at a pinned revision (adapt to taste)
curl -s "https://huggingface.co/api/models/<org>/<repo>/tree/<revision>?recursive=true" \
  | jq -r '.[] | select(.type=="file") | "\(.size)\t\(.path)"' \
  | sort -k2
```

### Step 3 — Pull the gated sets first, at the pinned revision

The pattern for every pull is the same — `hf download` with `--revision`, `--local-dir`, and `--exclude` patterns that implement the canonical-set decision from Step 2:

```bash
hf download <org>/<repo> \
  --revision <full-sha> \
  --local-dir "$ARCHIVE/models/<org>-<name>" \
  --exclude "<duplicate-path-or-glob>"
```

Worked examples from the gated batch, in pull order:

```bash
# 1. LTX-2.5 — canonical set is the dev BF16 transformer set (71.38 GB)
hf download Lightricks/LTX-2.5 \
  --revision <full-sha> \
  --local-dir "$ARCHIVE/models/Lightricks-LTX-2.5"
# Inspect the tree first (Step 2) and exclude any distilled / FP8 variant
# directories you are not archiving — do not pull the whole repo blind.

# 2/3. FLUX.1-dev (33.74 GB) and FLUX.1-schnell (33.72 GB)
# Canonical set = the diffusers layout; exclude the single-file duplicate
# of the transformer (filename below as in the current tree — confirm it
# against your Step 2 listing before pulling).
hf download black-forest-labs/FLUX.1-dev \
  --revision <full-sha> \
  --local-dir "$ARCHIVE/models/black-forest-labs-FLUX.1-dev" \
  --exclude "flux1-dev.safetensors"
hf download black-forest-labs/FLUX.1-schnell \
  --revision <full-sha> \
  --local-dir "$ARCHIVE/models/black-forest-labs-FLUX.1-schnell" \
  --exclude "flux1-schnell.safetensors"

# 4. SD 3.5 Large — BF16 diffusers layout (27.62 GB of a 71.56 GB repo).
# Same pattern: exclude the single-file / alternate-precision copies your
# Step 2 listing shows; the diffusers tree is the canonical set.
hf download stabilityai/stable-diffusion-3.5-large \
  --revision <full-sha> \
  --local-dir "$ARCHIVE/models/stabilityai-stable-diffusion-3.5-large"

# 5. Stable Audio Open 1.0 — the single model.safetensors (4.85 GB)
hf download stabilityai/stable-audio-open-1.0 \
  --revision <full-sha> \
  --local-dir "$ARCHIVE/models/stabilityai-stable-audio-open-1.0"

# 6. pyannote chain (~0.03 GB) — small; take the whole repos
hf download pyannote/speaker-diarization-3.1 \
  --local-dir "$ARCHIVE/models/pyannote-speaker-diarization-3.1"
hf download pyannote/segmentation-3.0 \
  --local-dir "$ARCHIVE/models/pyannote-segmentation-3.0"
hf download pyannote/wespeaker-voxceleb-resnet34-LM \
  --local-dir "$ARCHIVE/models/pyannote-wespeaker-voxceleb-resnet34-LM"
```

Two canonical-set patterns worth copying for the public repos:

```bash
# gpt-oss — drop the duplicated layouts; keep the root set only
hf download openai/gpt-oss-120b \
  --revision b5c939de8f754692c1647ca79fbf85e8c1e70f8a \
  --local-dir "$ARCHIVE/models/openai-gpt-oss-120b" \
  --exclude "original/*" --exclude "metal/*"

# whisper-large-v3 — 3.09 GB of a 31.7 GB repo: the fp16 safetensors
# plus the small config/tokenizer files, nothing else
hf download openai/whisper-large-v3 \
  --local-dir "$ARCHIVE/models/openai-whisper-large-v3" \
  --include "*.safetensors" --include "*.json" --include "*.txt" \
  --include "*.tiktoken" --include "merges*"
# Check the Step 2 tree listing for your revision and trim the includes
# to what is actually there — the point is: no .bin / .pt duplicates.
```

And the exception set — named files only, never the repo:

```bash
hf download antirez/deepseek-v4-gguf \
  --revision f71f23d552d664e523b422157b2befbf74040380 \
  --local-dir "$ARCHIVE/models/antirez-deepseek-v4-gguf-ds4-set" \
  "DeepSeek-V4-Flash-IQ2XXS-w2Q2K-AProjQ8-SExpQ8-OutQ8-chat-v2-imatrix.gguf" \
  "DeepSeek-V4-Flash-MTP-Q4K-Q8_0-F32.gguf" \
  "DeepSeek-V4-Flash-Vision-Encoder.gguf"
```

And a Mistral dense coder — one layout only, never both:

```bash
# Devstral-Small-2 — the repo ships consolidated AND sharded copies of the
# same weights (25.79 + 25.80 GB). Take the sharded set; exclude the other.
hf download mistralai/Devstral-Small-2-24B-Instruct-2512 \
  --revision 55c5b41e98c2dbd21b0c8afffc540dcfc9eb5128 \
  --local-dir "$ARCHIVE/models/mistralai-Devstral-Small-2-24B" \
  --exclude "consolidated*.safetensors"
```

Use `hf download … --dry-run` (current CLI) or the Step 2 tree sum to confirm the expected size *before* a multi-hundred-GB pull starts.

### Step 4 — Generate the sha256 manifest for the model, immediately

```bash
cd "$ARCHIVE/models/<org>-<name>"
find . -type f ! -path './.cache/*' -print0 | sort -z \
  | xargs -0 sha256sum > "$ARCHIVE/checksums/<org>-<name>.sha256"
```

Do this at pull time, before the files move anywhere. This file is the archive's proof of what "correct" means for that model, forever.

### Step 5 — Generate par2 parity at 10%

```bash
cd "$ARCHIVE/models/<org>-<name>"
find . -type f ! -path './.cache/*' -print0 \
  | xargs -0 par2 create -r10 -n1 \
      "$ARCHIVE/parity/<org>-<name>.par2" --
```

For very large multi-shard sets, generating one parity set per shard file is an acceptable equivalent — same 10% redundancy, smaller repair units. Either way: parity is generated per model, at pull time, not as a later batch job that quietly never happens. If you are building in stages, checksums-first with parity generated when a model reaches its long-term storage is an acceptable order — but deferred parity has to be tracked in the log (Step 8), or it will silently never exist.

### Step 6 — Verify, three ways

```bash
# 1. Checksums, against the manifest you just made
cd "$ARCHIVE/models/<org>-<name>"
sha256sum -c "$ARCHIVE/checksums/<org>-<name>.sha256"

# 2. Parity (where generated)
par2 verify "$ARCHIVE/parity/<org>-<name>.par2"

# 3. Smoke test: the weights actually load
# e.g. open the config + one shard with your engine of choice
# (transformers / llama.cpp / ComfyUI) before you call the model archived.
```

### Step 7 — Mirror it, then re-verify on the target

Copy each completed model to the second drive of the mirror, then run `sha256sum -c` *on the target copy*. Only a model that exists twice, with both copies verified, counts as archived. Until then it is a download, not an archive.

### Step 8 — Log it

One line per model in your copy of the list: repo, revision, date pulled, canonical size, checksum file name, parity status, license file. Future you, mid-incident, is the audience.

## Keeping the list current

Models earn, hold, or lose their ring the same way they got it: a verification pass against the primary APIs, judged on the three importance questions at the top of this document. New generations replace their predecessors in the Core (the old generation drops a ring, it does not vanish); new lineages enter at Ring 2 until they prove a job; the Outer Ring is reviewed whenever a license changes — a license loosening is the most common way an outer entry gets promoted, and a tightening is how a listed model gets flagged for priority pulling under rule 6. Sizes and revisions are as verified on 2026-11-14, with the 2026-12-29 update verified on that date; upstream repos change, and a re-verification that finds a changed revision is a finding, not a nuisance.

---

*Model names, licenses, and trademarks belong to their respective owners. Archiving a model does not change its license — several entries above are non-commercial or community-licensed, and are flagged as such in the tables.*

