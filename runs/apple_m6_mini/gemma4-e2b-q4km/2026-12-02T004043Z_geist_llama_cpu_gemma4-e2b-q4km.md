# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 938.91 ± 0.76 | 283.57 ± 0.09 | +231.11% | 72.09 ± 0.04 | 65.98 ± 0.09 | +9.26% |
| 256 | 1007.23 ± 0.90 | 280.43 ± 0.27 | +259.18% | 70.00 ± 0.03 | 63.50 ± 0.05 | +10.23% |
| 512 | 997.92 ± 0.73 | 275.42 ± 0.22 | +262.33% | 66.36 ± 0.08 | 62.09 ± 0.04 | +6.89% |
| 1024 | 958.36 ± 0.44 | 260.92 ± 0.39 | +267.30% | 63.78 ± 0.12 | 60.06 ± 0.09 | +6.20% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
