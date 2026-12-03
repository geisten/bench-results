# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 117.32 ± 0.39 | 127.19 ± 2.24 | -7.76% | 13.46 ± 0.05 | 11.95 ± 0.27 | +12.62% |
| 256 | 110.01 ± 0.39 | 103.95 ± 2.09 | +5.83% | 13.44 ± 0.05 | 11.79 ± 0.10 | +14.03% |
| 512 | 105.35 ± 0.23 | 96.55 ± 0.93 | +9.11% | 13.35 ± 0.07 | 11.53 ± 0.18 | +15.78% |
| 1024 | 100.22 ± 0.33 | 94.68 ± 0.40 | +5.86% | 13.13 ± 0.08 | 11.22 ± 0.07 | +17.10% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
