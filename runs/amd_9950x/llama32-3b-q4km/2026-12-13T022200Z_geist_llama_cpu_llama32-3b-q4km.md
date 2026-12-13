# Current CPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 739.98 ± 1.89 | 492.37 ± 3.89 | +50.29% | 37.35 ± 0.09 | 35.56 ± 0.03 | +5.04% |
| 256 | 742.81 ± 3.67 | 506.89 ± 4.01 | +46.54% | 37.21 ± 0.12 | 35.07 ± 0.05 | +6.11% |
| 512 | 733.05 ± 3.79 | 511.80 ± 3.08 | +43.23% | 36.92 ± 0.03 | 34.46 ± 0.04 | +7.12% |
| 1024 | 700.67 ± 5.77 | 495.96 ± 2.17 | +41.28% | 36.27 ± 0.06 | 33.24 ± 0.06 | +9.12% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
