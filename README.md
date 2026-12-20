# chonk-build

Standalone build pipeline for [V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp) — the CUDA extensions for llama.cpp that cache MoE experts in VRAM and overlap PCIe transfers, built to run **NemoChonk-Nano-95B** on an RTX 3090 — Ampere (sm_86) **CUDA 12.9 + 13.5** Linux binaries.

This repo holds **no source**. `.github/workflows/autobuild.yml` is home to one workflow:

- **autobuild** — daily poll of upstream `main`; when it moves (or on a forced dispatch) it clones upstream, builds via chonk's own `scripts/build_linux_cuda.sh --v2 --portable` (the release patch stack: chonk-v1.1 + v2-broadening + v2-sniper-strikes on the pinned llama.cpp base, sm_86 single `-real` SASS target), and publishes a GitHub Release with **bundled** (ships libcudart/libcublas/libcublasLt flat in `bin/`) and **system** (binaries only) variants per CUDA leg, plus `chonk_launch.py` + `scripts/run_chonk.sh` so `./scripts/run_chonk.sh --model ... --draft ...` works straight out of the tarball.

`.github/upstream-sha` tracks the last published upstream commit. A failed build publishes nothing (the last good release stays) and opens one `auto-build` issue; the next green run closes it.

## CUDA matrix

| leg | toolkit | note |
|---|---|---|
| `cuda12.9` | 12.9.2 | slim base image + pinned `*-12-9` components |
| `cuda13.5` | 13.5.1 | slim base image + pinned `*-13-5` components |

Adding a toolkit is one `matrix.include` row.

## Why a separate repo

Same pattern as `llamampere-build` / `UnbiasedStrata`: a standalone build repo keeps the pipeline independent of upstream's own release machinery (chonk.cpp releases are tag-driven, manual-dispatch builds), and gives the daily AOT cadence + failure-issue reporting without touching the fork.
