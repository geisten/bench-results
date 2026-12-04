# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1594.71 ± 21.43 | 584.13 ± 2.39 | +173.01% | 51.70 ± 0.20 | 44.06 ± 0.22 | +17.32% |
| 256 | 2005.97 ± 38.19 | 615.44 ± 8.36 | +225.94% | 51.41 ± 0.05 | 43.64 ± 0.18 | +17.81% |
| 512 | 2279.23 ± 14.46 | 623.10 ± 4.15 | +265.79% | 51.08 ± 0.32 | 43.13 ± 0.15 | +18.41% |
| 1024 | 2398.50 ± 35.95 | 601.99 ± 1.87 | +298.43% | 51.22 ± 0.13 | 42.92 ± 0.17 | +19.34% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
