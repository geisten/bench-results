# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 938.66 ± 0.77 | 283.80 ± 0.06 | +230.75% | 71.46 ± 0.04 | 66.34 ± 0.06 | +7.72% |
| 256 | 1006.36 ± 1.29 | 280.33 ± 0.17 | +258.99% | 69.40 ± 0.04 | 63.80 ± 0.06 | +8.79% |
| 512 | 998.60 ± 0.93 | 275.13 ± 0.77 | +262.96% | 65.71 ± 0.13 | 62.42 ± 0.04 | +5.28% |
| 1024 | 957.50 ± 1.13 | 260.83 ± 0.37 | +267.10% | 63.23 ± 0.07 | 60.43 ± 0.05 | +4.64% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
