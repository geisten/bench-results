# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 113.71 ± 1.58 | 107.15 ± 3.81 | +6.12% | 13.42 ± 0.15 | 11.17 ± 0.10 | +20.19% |
| 256 | 108.02 ± 0.70 | 77.49 ± 0.88 | +39.39% | 13.31 ± 0.11 | 11.14 ± 0.32 | +19.49% |
| 512 | 103.03 ± 0.66 | 68.56 ± 0.40 | +50.28% | 13.20 ± 0.13 | 10.51 ± 0.03 | +25.50% |
| 1024 | 98.48 ± 0.76 | 68.45 ± 0.77 | +43.87% | 12.97 ± 0.11 | 10.25 ± 0.03 | +26.49% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
