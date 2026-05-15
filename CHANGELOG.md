# Changelog

All notable changes to nanochat are summarized here.

This project does not currently publish tagged releases. Entries are grouped by
date and major development milestones from the Git history, README, leaderboard,
and experiment log. For detailed research notes, see [dev/LOG.md](dev/LOG.md).

## Unreleased

- Current package version: `0.1.0`.
- Latest recorded head while this changelog was generated: `dc54a1a`.
- Current focus remains reducing "Time-to-GPT-2" while keeping the codebase
  small, readable, and useful as an experimental full-stack LLM training harness.

## 2026-05-05

### Research

- Tried Dynamic Tanh (DyT) as a normalization replacement for d12-scale
  pretraining.
- Tested attention/non-attention alpha initializers, optional embedding DyT, and
  the paper's LLM embedding scaling.
- Result: negative. The variants did not beat the d12 baseline and reduced
  throughput by roughly 10%.

## 2026-04-03 to 2026-04-14

### Fixed

- Fixed initialization for smear and backout lambdas.
- Initialized the smear gate weight through `nn.init`.
- Added `setuptools` to CPU installs so CPU-only setup works cleanly.

## 2026-03-24 to 2026-03-26

### Changed

- Moved development-only dependencies into a separate dependency group so normal
  speedrun installs do not pull unnecessary packages.
- Removed non-essential legacy dependencies.
- Updated Muon Polar Express to cast with awareness of `COMPUTE_DTYPE`.
- Bumped the default data-to-parameter target ratio after a scaling-laws rerun.

### Fixed

- Fixed parameter logging and batch-size reporting issues.
- Updated scaling-law scripts after bigram embeddings were removed.
- Changed `disable_fp8` to use the meta device and avoid a temporary VRAM spike.

### Research

- Evaluated several `openai/parameter-golf` ideas, including LeakyReLU squared,
  partial RoPE, layer-normalization scaling, orthogonal initialization, and
  Exclusive Self Attention.
- Result: negative overall. Some ideas improved per-step quality but did not
  improve wall-clock time to target capability.

## 2026-03-14 to 2026-03-15

### Added

- Added the sixth Time-to-GPT-2 leaderboard entry.

### Changed

- Autoresearch round 2 introduced smear, backout, and hyperparameter tuning.
- Reduced Time-to-GPT-2 to about 99 minutes / 1.65 hours on the benchmark setup.
- Updated documentation and leaderboard numbering around the new result.

## 2026-03-09 to 2026-03-13

### Added

- Added the fifth Time-to-GPT-2 leaderboard entry from autoresearch round 1.

### Changed

- Reduced Time-to-GPT-2 from about 2.02 hours to 1.80 hours.
- Fixed the MMLU main split name from `train` to `auxiliary_train`.
- Cleaned up help text, README text, and comments.

## 2026-03-02 to 2026-03-06

### Changed

- Switched the pretraining dataset from FineWeb-EDU 100B to NVIDIA ClimbMix 400B.
- Updated the data directory split so ClimbMix data is separated from legacy
  FineWeb-EDU data.
- Reduced the GPT-2-capability speedrun from about 2.76 hours to about
  2.01 hours.
- Replaced `torch.amp.autocast` with explicit dtype management through a single
  `COMPUTE_DTYPE` global.
- Added a custom `Linear` layer that casts weights to the input dtype during
  forward.
- Added fp16 training support with `GradScaler`.
- Tuned logit softcap, with `20` selected as the default.

### Fixed

- Restored completion-only loss masking in the SFT dataloader.
- Ensured inputs and targets are contiguous.
- Updated README and leaderboard documentation for the ClimbMix speedrun.

### Breaking Changes

- The default pretraining dataset changed from FineWeb-EDU to ClimbMix. Existing
  users need to download the new shards or rely on the legacy fallback behavior.

## 2026-02-16 to 2026-02-20

### Changed

- Upgraded `chat_sft.py` to better match the pretraining script.
- Added optimizer-state warm-starting for SFT by default.
- Reworked SFT learning-rate scheduling to use warmup, constant, and warmdown
  phases.
- Made SFT inherit batch sizes and learning rates from pretrained checkpoint
  metadata by default.
- Added periodic ChatCORE evaluation during SFT.
- Disabled Python GC after the first SFT step and used periodic manual
  collection, mirroring the pretraining script.

### Fixed

- Fixed precision setting bugs.
- Fixed a mock model device definition.
- Fixed a small FP8 conversion issue by skipping tiny matmuls.

### Research

- Tested several pretraining data alternatives and mixtures. FineWeb and a
  FinePDFs/DCLM/FineWeb-EDU mixture did not improve on FineWeb-EDU.
- Documented a DeepSeekV3-style Mixture of Experts experiment. The MoE variant
  improved per-step validation loss but lost on wall-clock time because routing
  and grouped-matmul overhead dominated at nanochat's target scale.

## 2026-02-03 to 2026-02-15

### Added

- Added FP8 training support, initially through torchao and then through a local
  API-compatible `Float8Linear` implementation.
- Added Time-to-GPT-2 leaderboard entries for FP8 and automatic batch-size
  scaling.

### Changed

- Replaced the torchao dependency with nanochat's own simpler FP8 implementation.
- Saved FP8 tensors in autograd context instead of full-precision inputs.
- Removed redundant gradient quantization.
- Automatically calculated optimal total batch size by model depth. For d26,
  this moved the target batch from 0.5M to 1M tokens.
- Tuned d26 training ratios and miniseries settings.
- Clarified MFU reporting and optimizer comments.

### Research

- Tried SwiGLU in place of `relu^2`; result was negative.
- Recorded batch-ramp experiments; the gains were too small to merge.

## 2026-01-29 to 2026-02-02

### Added

- Added the initial Time-to-GPT-2 leaderboard entries.
- Added the `MuonAdamW` optimizer by combining AdamW and Muon into a single
  optimizer.
- Added Blackwell / SM100 support through SDPA fallback.

### Changed

- Simplified base evaluation by merging `base_loss` and `base_eval`.
- Cleaned up the original tokenizing distributed dataloader.
- Improved dataloader efficiency by reducing Python object churn.
- Added explicit GC management during long training runs.
- Removed leftover midtraining references and simplified the README around the
  main training path.
- Updated speedrun settings after discovering d24 OOM behavior on 8xH100.

### Fixed

- Fixed `chat_sft.py` so the attention window is preserved.
- Fixed broken imports and refactor path issues.
- Fixed `generate()` behavior when `top_k=0`.
- Fixed SDPA KV-cache decoding with sliding windows.
- Fixed README BibTeX escaping.

## 2026-01-17 to 2026-01-28

### Changed

- Moved runnable shell scripts into the `runs/` directory to reduce root-level
  clutter.
- Improved CPU/MPS example settings so the model can train and answer simple
  prompts on Apple Silicon.
- Updated default `GPTConfig` values for clarity.
- Improved MFU reporting by detecting GPU type and peak FLOPs.
- Tuned Adam beta settings and scaling-law analysis scripts.

### Fixed

- Fixed KV-cache dtype assumptions for CPU/MPS paths.
- Fixed odd-depth crashes caused by FA3 head-dimension requirements.
- Fixed BOS best-fit token waste by cropping the shortest document.
- Added engine tests for core invariants.
- Fixed `WANDB_RUN` passing in `runs/runcpu.sh`.

### Research

- Tried engram and engram-lite ideas inspired by modded-nanogpt.
- Reverted engram after it did not improve larger-scale results enough to keep.

