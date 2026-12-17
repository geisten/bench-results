# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 936.08 ± 2.33 | 283.68 ± 0.11 | +229.98% | 72.22 ± 0.06 | 66.55 ± 0.02 | +8.52% |
| 256 | 1004.28 ± 1.16 | 280.22 ± 0.07 | +258.39% | 70.14 ± 0.05 | 63.98 ± 0.09 | +9.62% |
| 512 | 993.74 ± 4.10 | 275.00 ± 0.16 | +261.36% | 66.50 ± 0.05 | 62.56 ± 0.07 | +6.29% |
| 1024 | 953.67 ± 2.34 | 260.70 ± 0.67 | +265.81% | 63.88 ± 0.05 | 60.63 ± 0.03 | +5.36% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
