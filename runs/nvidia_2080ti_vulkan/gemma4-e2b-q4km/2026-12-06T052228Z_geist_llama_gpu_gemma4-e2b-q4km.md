# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5957.64 ± 12.34 | 3806.72 ± 9.04 | +56.50% | 164.62 ± 0.14 | 174.27 ± 0.37 | -5.54% |
| 256 | 9985.76 ± 44.60 | 4673.05 ± 13.83 | +113.69% | 164.50 ± 0.28 | 166.13 ± 0.85 | -0.98% |
| 512 | 14476.37 ± 66.40 | 5152.35 ± 11.01 | +180.97% | 163.42 ± 0.21 | 164.28 ± 0.38 | -0.52% |
| 1024 | 14866.22 ± 36.97 | 4607.08 ± 9.42 | +222.68% | 162.80 ± 0.16 | 163.07 ± 0.92 | -0.16% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
