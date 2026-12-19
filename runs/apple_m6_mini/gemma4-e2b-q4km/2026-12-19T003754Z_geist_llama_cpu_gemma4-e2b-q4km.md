# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 937.69 ± 2.14 | 283.63 ± 0.17 | +230.60% | 72.55 ± 0.03 | 66.59 ± 0.06 | +8.95% |
| 256 | 1004.13 ± 0.88 | 280.28 ± 0.23 | +258.26% | 70.40 ± 0.07 | 63.99 ± 0.06 | +10.01% |
| 512 | 994.81 ± 4.28 | 274.73 ± 0.39 | +262.11% | 66.81 ± 0.04 | 62.60 ± 0.03 | +6.74% |
| 1024 | 954.54 ± 2.04 | 259.90 ± 0.87 | +267.27% | 64.24 ± 0.02 | 60.61 ± 0.09 | +5.99% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
