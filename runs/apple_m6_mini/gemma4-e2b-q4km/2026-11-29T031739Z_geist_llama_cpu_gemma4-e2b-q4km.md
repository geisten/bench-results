# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 938.33 ± 0.42 | 283.55 ± 0.08 | +230.92% | 72.33 ± 0.09 | 65.65 ± 0.09 | +10.19% |
| 256 | 1005.91 ± 0.57 | 280.37 ± 0.12 | +258.78% | 70.25 ± 0.07 | 63.20 ± 0.11 | +11.15% |
| 512 | 996.74 ± 1.63 | 275.48 ± 0.42 | +261.82% | 66.62 ± 0.06 | 61.93 ± 0.12 | +7.59% |
| 1024 | 957.31 ± 0.60 | 260.74 ± 0.43 | +267.16% | 64.04 ± 0.04 | 59.77 ± 0.08 | +7.13% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
