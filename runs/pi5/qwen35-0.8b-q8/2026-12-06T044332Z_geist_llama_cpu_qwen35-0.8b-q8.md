# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 117.08 ± 0.33 | 127.15 ± 2.58 | -7.92% | 13.68 ± 0.04 | 11.64 ± 0.19 | +17.46% |
| 256 | 109.94 ± 0.27 | 103.02 ± 0.94 | +6.72% | 13.62 ± 0.09 | 11.93 ± 0.24 | +14.23% |
| 512 | 105.30 ± 0.15 | 96.40 ± 0.56 | +9.23% | 13.58 ± 0.06 | 11.53 ± 0.06 | +17.70% |
| 1024 | 100.22 ± 0.15 | 94.60 ± 0.30 | +5.93% | 13.31 ± 0.09 | 11.26 ± 0.03 | +18.23% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
