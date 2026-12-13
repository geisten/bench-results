# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 936.18 ± 0.90 | 283.51 ± 0.12 | +230.21% | 72.19 ± 0.03 | 65.99 ± 0.08 | +9.39% |
| 256 | 1004.78 ± 1.24 | 280.18 ± 0.16 | +258.62% | 70.11 ± 0.03 | 63.54 ± 0.10 | +10.34% |
| 512 | 989.72 ± 0.91 | 274.66 ± 0.24 | +260.34% | 66.52 ± 0.08 | 62.12 ± 0.14 | +7.09% |
| 1024 | 954.52 ± 1.36 | 260.20 ± 0.42 | +266.85% | 63.96 ± 0.04 | 60.04 ± 0.11 | +6.53% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
