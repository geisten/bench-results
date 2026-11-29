# Current CPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 733.29 ± 4.39 | 491.34 ± 2.93 | +49.24% | 37.01 ± 0.11 | 35.19 ± 0.10 | +5.17% |
| 256 | 732.84 ± 7.52 | 499.07 ± 5.27 | +46.84% | 37.04 ± 0.10 | 34.90 ± 0.05 | +6.13% |
| 512 | 707.72 ± 9.45 | 505.90 ± 4.40 | +39.89% | 36.64 ± 0.10 | 34.25 ± 0.05 | +6.98% |
| 1024 | 676.10 ± 10.28 | 493.09 ± 1.62 | +37.11% | 36.07 ± 0.12 | 33.09 ± 0.04 | +9.02% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
