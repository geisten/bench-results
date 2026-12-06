# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 938.20 ± 1.02 | 283.45 ± 0.17 | +230.99% | 72.42 ± 0.06 | 65.75 ± 0.06 | +10.14% |
| 256 | 1007.36 ± 0.89 | 280.21 ± 0.24 | +259.50% | 70.30 ± 0.06 | 63.20 ± 0.16 | +11.22% |
| 512 | 997.85 ± 0.84 | 275.35 ± 0.75 | +262.39% | 66.72 ± 0.03 | 61.94 ± 0.10 | +7.72% |
| 1024 | 957.69 ± 0.49 | 260.99 ± 0.49 | +266.95% | 64.06 ± 0.09 | 59.93 ± 0.06 | +6.88% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
