# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1000.25 ± 0.68 | 925.19 ± 3.93 | +8.11% | 147.43 ± 0.25 | 136.34 ± 0.10 | +8.13% |
| 256 | 993.56 ± 0.44 | 906.76 ± 3.70 | +9.57% | 146.39 ± 0.32 | 134.46 ± 0.06 | +8.88% |
| 512 | 979.72 ± 0.54 | 894.00 ± 3.81 | +9.59% | 143.53 ± 0.18 | 133.23 ± 0.13 | +7.74% |
| 1024 | 947.39 ± 0.23 | 870.75 ± 0.80 | +8.80% | 138.54 ± 0.27 | 131.03 ± 0.04 | +5.74% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
