# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1002.93 ± 1.02 | 923.46 ± 4.91 | +8.61% | 146.65 ± 0.21 | 135.97 ± 0.08 | +7.86% |
| 256 | 997.04 ± 0.58 | 909.54 ± 3.71 | +9.62% | 145.16 ± 0.27 | 133.94 ± 0.03 | +8.38% |
| 512 | 981.80 ± 0.56 | 891.03 ± 1.80 | +10.19% | 142.67 ± 0.12 | 132.78 ± 0.11 | +7.45% |
| 1024 | 948.90 ± 1.15 | 865.50 ± 0.82 | +9.64% | 137.49 ± 0.18 | 130.58 ± 0.06 | +5.29% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
