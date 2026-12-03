# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1002.62 ± 0.70 | 925.05 ± 3.27 | +8.38% | 146.25 ± 0.24 | 135.01 ± 0.29 | +8.32% |
| 256 | 996.72 ± 0.73 | 905.56 ± 3.72 | +10.07% | 144.91 ± 0.25 | 133.04 ± 0.15 | +8.92% |
| 512 | 982.13 ± 0.84 | 887.79 ± 2.50 | +10.63% | 142.38 ± 0.19 | 131.98 ± 0.06 | +7.88% |
| 1024 | 949.94 ± 0.77 | 859.97 ± 2.67 | +10.46% | 137.13 ± 0.41 | 129.79 ± 0.12 | +5.66% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
