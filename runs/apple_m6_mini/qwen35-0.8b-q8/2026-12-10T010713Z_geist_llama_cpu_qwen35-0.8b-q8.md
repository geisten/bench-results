# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1003.75 ± 0.54 | 924.42 ± 3.10 | +8.58% | 147.42 ± 0.32 | 136.47 ± 0.19 | +8.02% |
| 256 | 997.14 ± 0.95 | 909.01 ± 4.11 | +9.70% | 146.36 ± 0.11 | 134.50 ± 0.10 | +8.82% |
| 512 | 982.65 ± 0.35 | 892.71 ± 3.40 | +10.08% | 143.76 ± 0.24 | 133.35 ± 0.14 | +7.80% |
| 1024 | 949.02 ± 0.80 | 868.86 ± 1.39 | +9.23% | 138.52 ± 0.25 | 131.28 ± 0.08 | +5.51% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
