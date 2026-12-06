# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1205.18 ± 0.86 | 1406.26 ± 2.12 | -14.30% | 181.87 ± 0.15 | 191.16 ± 0.15 | -4.86% |
| 256 | 1120.70 ± 0.51 | 1364.03 ± 0.65 | -17.84% | 165.97 ± 0.28 | 164.53 ± 0.17 | +0.88% |
| 512 | 967.61 ± 0.94 | 1253.60 ± 1.18 | -22.81% | 141.33 ± 0.17 | 147.12 ± 0.30 | -3.93% |
| 1024 | 759.25 ± 0.18 | 1065.14 ± 0.77 | -28.72% | 108.85 ± 0.26 | 114.09 ± 0.58 | -4.59% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
