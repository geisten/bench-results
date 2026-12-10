# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 941.47 ± 1.40 | 283.89 ± 0.12 | +231.63% | 72.87 ± 0.02 | 66.86 ± 0.04 | +8.99% |
| 256 | 1008.29 ± 0.41 | 280.56 ± 0.22 | +259.38% | 70.75 ± 0.02 | 64.27 ± 0.02 | +10.08% |
| 512 | 1000.12 ± 1.95 | 275.89 ± 0.55 | +262.51% | 67.14 ± 0.02 | 62.83 ± 0.05 | +6.87% |
| 1024 | 959.39 ± 0.53 | 261.30 ± 0.42 | +267.17% | 64.53 ± 0.02 | 60.91 ± 0.04 | +5.94% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
