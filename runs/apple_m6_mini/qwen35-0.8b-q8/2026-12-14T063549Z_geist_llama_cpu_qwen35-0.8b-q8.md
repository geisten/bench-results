# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 971.06 ± 3.30 | 919.61 ± 3.26 | +5.59% | 139.04 ± 0.30 | 135.97 ± 0.56 | +2.26% |
| 256 | 967.25 ± 2.06 | 903.63 ± 3.56 | +7.04% | 138.33 ± 0.33 | 134.05 ± 0.58 | +3.19% |
| 512 | 954.16 ± 3.48 | 891.16 ± 1.72 | +7.07% | 136.20 ± 0.36 | 132.79 ± 0.50 | +2.57% |
| 1024 | 923.87 ± 1.35 | 865.41 ± 1.36 | +6.75% | 131.46 ± 0.14 | 130.69 ± 0.48 | +0.59% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
