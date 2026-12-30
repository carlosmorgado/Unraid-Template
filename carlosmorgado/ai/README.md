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

## Measurements

Ryzen 9 3900X, 32 GB RAM, RTX 5070 Ti 16 GB. One run each.

| | Default | `resident-experts=on` |
|---|---|---|
| Free RAM, model loaded | 4.0 GiB | to be measured |
| Strata RAM | 19.3 GiB | to be measured |
| Experts on the GPU | 9,680 of 10,240 | to be measured |
| Writing, short prompt | 224 tokens/s | to be measured |
| Writing, 37,748-token prompt | 168 tokens/s | to be measured |
| Reading, 37,748-token prompt | 9,291 tokens/s | to be measured |
| Arithmetic, tool call, long-text recall | all passed | to be measured |

## If RAM is still short

1. Context `64k`: saves about 0.6 GiB (estimate), but leaves less room for long jobs.
2. Model `GSQ-RCO-IQ2_S`: saves about 2 GiB (estimate), with lower benchmark scores. Change Preset too.
