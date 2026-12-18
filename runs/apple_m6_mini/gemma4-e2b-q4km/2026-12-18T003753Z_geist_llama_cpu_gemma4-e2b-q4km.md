# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 935.93 ± 1.18 | 283.66 ± 0.14 | +229.95% | 72.50 ± 0.04 | 66.61 ± 0.07 | +8.84% |
| 256 | 1003.61 ± 0.76 | 280.04 ± 0.19 | +258.38% | 70.38 ± 0.04 | 64.00 ± 0.03 | +9.97% |
| 512 | 998.54 ± 2.40 | 274.81 ± 0.17 | +263.35% | 66.71 ± 0.05 | 62.62 ± 0.04 | +6.53% |
| 1024 | 954.38 ± 1.51 | 260.11 ± 0.65 | +266.91% | 64.09 ± 0.08 | 60.61 ± 0.06 | +5.75% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
