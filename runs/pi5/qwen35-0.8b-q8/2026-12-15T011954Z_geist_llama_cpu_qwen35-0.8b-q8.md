# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 115.20 ± 1.72 | 111.17 ± 3.73 | +3.63% | 13.52 ± 0.09 | 10.89 ± 0.17 | +24.21% |
| 256 | 108.86 ± 0.76 | 105.81 ± 8.07 | +2.89% | 13.46 ± 0.03 | 10.83 ± 0.09 | +24.30% |
| 512 | 104.21 ± 0.74 | 72.48 ± 4.50 | +43.78% | 13.36 ± 0.06 | 10.56 ± 0.03 | +26.51% |
| 1024 | 99.44 ± 0.40 | 70.71 ± 2.10 | +40.64% | 12.99 ± 0.13 | 10.35 ± 0.02 | +25.49% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
