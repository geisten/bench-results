# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 937.83 ± 2.93 | 283.74 ± 0.06 | +230.53% | 72.50 ± 0.02 | 66.61 ± 0.06 | +8.84% |
| 256 | 1004.31 ± 0.50 | 280.15 ± 0.13 | +258.49% | 70.35 ± 0.05 | 63.99 ± 0.05 | +9.94% |
| 512 | 993.97 ± 4.36 | 274.81 ± 0.56 | +261.70% | 66.60 ± 0.05 | 62.61 ± 0.05 | +6.37% |
| 1024 | 954.67 ± 1.32 | 260.54 ± 0.71 | +266.42% | 64.08 ± 0.06 | 60.61 ± 0.05 | +5.72% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
