# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 117.33 ± 0.70 | 117.28 ± 3.43 | +0.05% | 13.58 ± 0.06 | 11.75 ± 0.24 | +15.59% |
| 256 | 109.57 ± 0.78 | 103.61 ± 0.28 | +5.75% | 13.44 ± 0.05 | 11.91 ± 0.13 | +12.81% |
| 512 | 105.13 ± 0.38 | 84.58 ± 12.91 | +24.30% | 13.32 ± 0.05 | 11.27 ± 0.18 | +18.22% |
| 1024 | 100.46 ± 0.17 | 74.72 ± 7.21 | +34.45% | 13.06 ± 0.09 | 10.88 ± 0.06 | +19.98% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
