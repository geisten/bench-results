# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 116.47 ± 1.38 | 127.35 ± 3.34 | -8.54% | 13.38 ± 0.11 | 12.09 ± 0.15 | +10.67% |
| 256 | 109.62 ± 0.80 | 112.86 ± 1.51 | -2.87% | 13.36 ± 0.07 | 11.76 ± 0.04 | +13.61% |
| 512 | 105.25 ± 0.55 | 99.73 ± 3.07 | +5.53% | 13.24 ± 0.05 | 11.61 ± 0.03 | +13.99% |
| 1024 | 100.42 ± 0.24 | 98.61 ± 3.95 | +1.84% | 12.93 ± 0.13 | 11.31 ± 0.03 | +14.31% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
