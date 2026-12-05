# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 938.82 ± 0.93 | 283.65 ± 0.15 | +230.98% | 71.74 ± 0.06 | 66.26 ± 0.06 | +8.26% |
| 256 | 1005.76 ± 0.75 | 280.40 ± 0.19 | +258.69% | 69.67 ± 0.04 | 63.65 ± 0.07 | +9.45% |
| 512 | 997.64 ± 0.94 | 275.95 ± 0.22 | +261.53% | 66.16 ± 0.03 | 62.29 ± 0.06 | +6.22% |
| 1024 | 957.82 ± 0.44 | 260.83 ± 0.40 | +267.22% | 63.56 ± 0.08 | 60.33 ± 0.05 | +5.36% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
