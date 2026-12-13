# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1199.87 ± 1.00 | 1403.83 ± 1.11 | -14.53% | 181.82 ± 0.21 | 190.70 ± 0.54 | -4.66% |
| 256 | 1122.32 ± 0.74 | 1363.40 ± 1.32 | -17.68% | 166.18 ± 0.13 | 163.08 ± 0.63 | +1.90% |
| 512 | 966.44 ± 0.68 | 1255.46 ± 1.40 | -23.02% | 141.35 ± 0.13 | 143.60 ± 1.13 | -1.57% |
| 1024 | 759.81 ± 0.24 | 1060.15 ± 1.88 | -28.33% | 108.78 ± 0.16 | 107.08 ± 1.03 | +1.59% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
