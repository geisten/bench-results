# Current CPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 737.30 ± 2.62 | 497.16 ± 3.74 | +48.30% | 37.29 ± 0.12 | 35.49 ± 0.04 | +5.07% |
| 256 | 745.28 ± 1.71 | 510.75 ± 2.75 | +45.92% | 37.16 ± 0.08 | 34.98 ± 0.08 | +6.22% |
| 512 | 729.59 ± 2.73 | 514.29 ± 0.85 | +41.86% | 36.83 ± 0.08 | 34.38 ± 0.06 | +7.13% |
| 1024 | 700.40 ± 1.47 | 498.20 ± 1.60 | +40.59% | 36.18 ± 0.09 | 33.17 ± 0.05 | +9.08% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
