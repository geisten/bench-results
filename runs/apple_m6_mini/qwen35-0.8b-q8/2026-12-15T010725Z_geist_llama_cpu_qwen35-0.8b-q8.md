# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 982.89 ± 2.62 | 914.74 ± 4.39 | +7.45% | 141.07 ± 0.24 | 134.89 ± 0.20 | +4.58% |
| 256 | 977.83 ± 0.81 | 903.43 ± 4.94 | +8.24% | 140.11 ± 0.10 | 132.84 ± 0.25 | +5.48% |
| 512 | 965.07 ± 0.47 | 884.08 ± 3.52 | +9.16% | 137.88 ± 0.13 | 131.76 ± 0.30 | +4.65% |
| 1024 | 932.58 ± 0.37 | 853.69 ± 3.51 | +9.24% | 133.24 ± 0.21 | 129.58 ± 0.21 | +2.82% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
