# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 115.87 ± 0.89 | 119.52 ± 1.36 | -3.06% | 13.26 ± 0.03 | 11.74 ± 0.23 | +12.99% |
| 256 | 109.29 ± 0.40 | 90.69 ± 0.42 | +20.51% | 13.29 ± 0.07 | 11.67 ± 0.29 | +13.90% |
| 512 | 104.52 ± 0.29 | 82.15 ± 1.02 | +27.23% | 13.22 ± 0.06 | 11.49 ± 0.13 | +15.06% |
| 1024 | 99.77 ± 0.17 | 80.63 ± 0.39 | +23.73% | 12.88 ± 0.12 | 11.12 ± 0.02 | +15.84% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
