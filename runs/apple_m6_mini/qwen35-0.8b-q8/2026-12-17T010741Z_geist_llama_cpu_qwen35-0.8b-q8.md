# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 997.89 ± 1.51 | 921.58 ± 3.32 | +8.28% | 146.78 ± 0.16 | 136.20 ± 0.12 | +7.77% |
| 256 | 993.23 ± 0.94 | 901.93 ± 5.96 | +10.12% | 145.42 ± 0.19 | 134.18 ± 0.15 | +8.38% |
| 512 | 978.60 ± 0.44 | 883.53 ± 2.98 | +10.76% | 142.98 ± 0.19 | 133.09 ± 0.16 | +7.43% |
| 1024 | 946.00 ± 0.39 | 863.15 ± 2.70 | +9.60% | 137.84 ± 0.34 | 130.74 ± 0.16 | +5.43% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
