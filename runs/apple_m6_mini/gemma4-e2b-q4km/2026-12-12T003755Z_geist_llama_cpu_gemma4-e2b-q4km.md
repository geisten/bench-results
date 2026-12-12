# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 942.73 ± 1.75 | 284.05 ± 0.06 | +231.89% | 72.63 ± 0.09 | 66.88 ± 0.02 | +8.61% |
| 256 | 1009.60 ± 0.22 | 280.88 ± 0.27 | +259.44% | 70.56 ± 0.03 | 64.26 ± 0.02 | +9.80% |
| 512 | 1000.43 ± 4.77 | 275.68 ± 0.37 | +262.89% | 66.95 ± 0.06 | 62.85 ± 0.01 | +6.53% |
| 1024 | 960.19 ± 0.59 | 261.04 ± 0.84 | +267.83% | 64.33 ± 0.05 | 60.88 ± 0.04 | +5.65% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
