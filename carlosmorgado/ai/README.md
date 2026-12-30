# Strata configuration

Settings used by [strata.xml](strata.xml), tuned for a 16 GB NVIDIA card in a 32 GB server that also runs other services. The template is the source of truth; this page explains the choices.

| Setting | Value | Why |
|---|---|---|
| Image | `ghcr.io/niko1221/strata:0.2.45-cuda13` | Pinned version |
| Model | Qwen4-35B-A3B, `GSQ-RCO-IQ3_XXS` | About 95% of its experts fit on a 16 GB card |
| Context | `128k` | Room for long agent jobs |
| Parallel requests | `1` | Each extra slot takes more memory |
| KV cache | `int8` | Strata's recommendation for this model |
| Drafting | `mtp` | Faster writing; the model checks each guess |
| Vision | `off` | Saves memory |
| Engine settings | `resident-experts=on` | Frees RAM, see below |
| CPU shares | `256` | Other containers get the CPU first |
| OOM score | `1000` | Linux stops Strata first if RAM runs out |

## resident-experts

The model is a mixture of 10,240 experts. By default Strata keeps all of them in RAM (11.3 GiB) as well as most of them on the GPU.

With `resident-experts=on`, RAM keeps the experts that are not on the GPU, plus some the GPU reloads after long prompts. The model, compression and context do not change. Long prompts may be read more slowly.

To undo it, set `resident-experts=off` and apply. Do not just empty the field: Strata may keep the old value in its saved preset.

## Before and after

Ryzen 9 3900X, 32 GB RAM, RTX 5070 Ti 16 GB. Measured on 2026-12-30 with nothing else using the GPU. Speeds come from the engine log.

| | Before (default) | After (`resident-experts=on`) |
|---|---|---|
| Free RAM, after the test | 4.0 GiB | 9.0 GiB |
| Strata RAM (Docker page) | 18.6 GiB | 14.5 GiB |
| Experts held in RAM | 11.3 GiB | 3.0 GiB |
| Experts on the GPU | 9,680 of 10,240 | 9,755 of 10,240 |
| GPU memory used | 94% | 94% |
| Writing, short prompt | 223 tokens/s | 212 tokens/s |
| Writing, 37,750-token prompt | 241 tokens/s | 247 tokens/s |
| Reading, 37,750-token prompt (two reads) | 9,385 and 7,135 tokens/s | 8,381 and 9,403 tokens/s |
| Arithmetic (3), tool call, long-text recall | all passed | all passed |
| Engine | 0.1.99 | 0.1.97 |

The engine version also changed between the two runs, so small speed differences cannot be put down to the setting alone.

## Known issue: engine version

The image is pinned and engine updates are off, but the engine has still varied between 0.1.97 and 0.1.99. The cause is not known. The first line of each start in the engine log (`state/strata/launch/<preset>.engine.log`) shows the version in use; `engine-version.json` does not reliably show it.

## If RAM is still short

1. Context `64k`: saves about 0.6 GiB (estimate), but leaves less room for long jobs.
2. Model `GSQ-RCO-IQ2_S`: saves about 2 GiB (estimate), with lower benchmark scores. Change Preset too.
