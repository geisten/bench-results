# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 998.14 ± 0.33 | 915.08 ± 1.35 | +9.08% | 145.91 ± 0.15 | 133.94 ± 0.21 | +8.94% |
| 256 | 992.21 ± 1.57 | 890.77 ± 9.60 | +11.39% | 144.66 ± 0.24 | 131.91 ± 0.31 | +9.66% |
| 512 | 978.43 ± 0.54 | 857.22 ± 2.92 | +14.14% | 142.14 ± 0.27 | 130.76 ± 0.09 | +8.70% |
| 1024 | 944.61 ± 0.60 | 833.10 ± 1.14 | +13.38% | 137.09 ± 0.26 | 128.54 ± 0.15 | +6.66% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
