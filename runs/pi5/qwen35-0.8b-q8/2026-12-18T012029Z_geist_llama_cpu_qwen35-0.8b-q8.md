# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 114.23 ± 2.10 | 119.07 ± 3.72 | -4.06% | 13.29 ± 0.08 | 11.72 ± 0.14 | +13.40% |
| 256 | 108.55 ± 0.70 | 93.84 ± 4.74 | +15.68% | 13.24 ± 0.09 | 11.86 ± 0.04 | +11.61% |
| 512 | 103.73 ± 0.74 | 81.26 ± 0.62 | +27.65% | 13.11 ± 0.11 | 11.02 ± 0.07 | +19.00% |
| 1024 | 99.21 ± 0.24 | 79.83 ± 0.67 | +24.28% | 12.88 ± 0.15 | 10.75 ± 0.03 | +19.84% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
