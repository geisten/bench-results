# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 941.68 ± 2.53 | 283.93 ± 0.11 | +231.66% | 72.67 ± 0.03 | 66.87 ± 0.05 | +8.67% |
| 256 | 1008.10 ± 0.35 | 280.60 ± 0.12 | +259.26% | 70.52 ± 0.03 | 64.25 ± 0.05 | +9.76% |
| 512 | 999.89 ± 1.53 | 276.12 ± 0.74 | +262.13% | 66.94 ± 0.04 | 62.84 ± 0.02 | +6.52% |
| 1024 | 959.47 ± 0.61 | 261.50 ± 0.57 | +266.92% | 64.33 ± 0.02 | 60.88 ± 0.02 | +5.67% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
