# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5938.06 ± 30.00 | 3806.95 ± 10.45 | +55.98% | 164.45 ± 0.57 | 174.24 ± 0.34 | -5.62% |
| 256 | 10013.51 ± 56.71 | 4669.22 ± 13.42 | +114.46% | 164.62 ± 0.48 | 166.08 ± 0.88 | -0.88% |
| 512 | 14505.29 ± 141.49 | 5144.16 ± 8.26 | +181.98% | 163.70 ± 0.52 | 164.51 ± 0.83 | -0.49% |
| 1024 | 14835.74 ± 48.56 | 4599.60 ± 13.64 | +222.54% | 162.50 ± 0.32 | 163.43 ± 1.39 | -0.57% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
