# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 116.60 ± 0.23 | 128.71 ± 1.96 | -9.41% | 13.48 ± 0.03 | 12.13 ± 0.17 | +11.11% |
| 256 | 109.43 ± 0.56 | 103.77 ± 3.44 | +5.46% | 13.41 ± 0.03 | 11.80 ± 0.07 | +13.66% |
| 512 | 104.87 ± 0.32 | 96.42 ± 0.55 | +8.76% | 13.35 ± 0.04 | 11.63 ± 0.03 | +14.75% |
| 1024 | 99.81 ± 0.14 | 94.68 ± 0.72 | +5.42% | 13.12 ± 0.03 | 11.31 ± 0.04 | +15.98% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
