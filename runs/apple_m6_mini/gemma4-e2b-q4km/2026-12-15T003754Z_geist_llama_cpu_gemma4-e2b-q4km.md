# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 936.17 ± 0.52 | 283.70 ± 0.11 | +229.99% | 72.38 ± 0.07 | 66.11 ± 0.12 | +9.48% |
| 256 | 1003.96 ± 0.85 | 280.01 ± 0.17 | +258.54% | 70.24 ± 0.06 | 63.59 ± 0.06 | +10.45% |
| 512 | 989.84 ± 1.80 | 274.50 ± 0.31 | +260.59% | 66.52 ± 0.08 | 62.24 ± 0.10 | +6.86% |
| 1024 | 954.13 ± 1.93 | 259.89 ± 0.90 | +267.13% | 63.93 ± 0.05 | 60.24 ± 0.05 | +6.13% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
