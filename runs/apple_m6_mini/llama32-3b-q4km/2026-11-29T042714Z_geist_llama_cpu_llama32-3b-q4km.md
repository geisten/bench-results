# Current CPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 249.47 ± 0.15 | 213.48 ± 0.14 | +16.86% | 53.70 ± 0.09 | 56.85 ± 0.03 | -5.54% |
| 256 | 245.22 ± 0.06 | 212.96 ± 0.10 | +15.15% | 52.31 ± 0.04 | 52.80 ± 0.07 | -0.93% |
| 512 | 235.50 ± 0.13 | 211.27 ± 0.53 | +11.47% | 49.61 ± 0.05 | 49.78 ± 0.10 | -0.34% |
| 1024 | 217.48 ± 0.10 | 202.14 ± 0.64 | +7.59% | 44.47 ± 0.05 | 44.03 ± 0.08 | +0.99% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
