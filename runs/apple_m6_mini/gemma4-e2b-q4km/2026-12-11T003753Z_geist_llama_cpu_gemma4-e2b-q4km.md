# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 941.77 ± 2.34 | 283.93 ± 0.07 | +231.69% | 72.73 ± 0.05 | 66.87 ± 0.03 | +8.76% |
| 256 | 1008.98 ± 0.84 | 280.73 ± 0.14 | +259.41% | 70.60 ± 0.08 | 64.25 ± 0.04 | +9.88% |
| 512 | 997.52 ± 1.43 | 276.18 ± 0.44 | +261.18% | 66.98 ± 0.06 | 62.83 ± 0.06 | +6.60% |
| 1024 | 959.17 ± 1.39 | 261.37 ± 0.57 | +266.98% | 64.39 ± 0.04 | 60.85 ± 0.04 | +5.82% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
