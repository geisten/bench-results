# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1599.81 ± 22.75 | 591.49 ± 1.67 | +170.47% | 51.71 ± 0.12 | 44.44 ± 0.12 | +16.36% |
| 256 | 2027.59 ± 11.67 | 622.13 ± 4.58 | +225.91% | 51.47 ± 0.07 | 43.65 ± 0.12 | +17.91% |
| 512 | 2294.99 ± 14.67 | 630.54 ± 1.92 | +263.97% | 51.40 ± 0.04 | 43.24 ± 0.16 | +18.88% |
| 1024 | 2427.39 ± 11.58 | 609.34 ± 3.21 | +298.36% | 51.18 ± 0.09 | 42.90 ± 0.17 | +19.29% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
