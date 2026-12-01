# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1001.90 ± 0.93 | 927.57 ± 3.89 | +8.01% | 146.31 ± 0.14 | 134.18 ± 0.65 | +9.04% |
| 256 | 997.39 ± 0.40 | 903.74 ± 3.24 | +10.36% | 145.01 ± 0.39 | 131.38 ± 1.07 | +10.37% |
| 512 | 982.09 ± 1.43 | 885.60 ± 3.67 | +10.90% | 142.57 ± 0.20 | 131.23 ± 0.60 | +8.65% |
| 1024 | 949.11 ± 0.60 | 857.68 ± 4.46 | +10.66% | 137.27 ± 0.16 | 128.95 ± 0.54 | +6.45% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
