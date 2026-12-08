# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 996.46 ± 0.27 | 924.76 ± 1.36 | +7.75% | 145.54 ± 0.10 | 136.84 ± 0.06 | +6.36% |
| 256 | 991.75 ± 0.53 | 909.17 ± 1.88 | +9.08% | 144.47 ± 0.12 | 134.91 ± 0.11 | +7.09% |
| 512 | 976.79 ± 1.23 | 896.57 ± 1.24 | +8.95% | 142.17 ± 0.04 | 133.66 ± 0.06 | +6.37% |
| 1024 | 944.45 ± 0.85 | 870.15 ± 0.56 | +8.54% | 137.19 ± 0.12 | 131.43 ± 0.07 | +4.38% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
