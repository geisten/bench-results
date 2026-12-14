# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 936.04 ± 1.13 | 283.42 ± 0.08 | +230.26% | 72.42 ± 0.07 | 65.18 ± 0.21 | +11.10% |
| 256 | 1003.64 ± 1.89 | 279.89 ± 0.11 | +258.59% | 70.18 ± 0.06 | 62.51 ± 0.18 | +12.28% |
| 512 | 994.33 ± 0.51 | 274.56 ± 0.51 | +262.15% | 66.60 ± 0.07 | 61.38 ± 0.16 | +8.52% |
| 1024 | 954.69 ± 2.12 | 259.90 ± 0.84 | +267.33% | 64.01 ± 0.10 | 59.41 ± 0.11 | +7.75% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
