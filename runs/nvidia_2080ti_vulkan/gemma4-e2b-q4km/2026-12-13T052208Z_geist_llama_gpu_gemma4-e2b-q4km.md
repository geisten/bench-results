# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5946.46 ± 18.68 | 3790.98 ± 20.69 | +56.86% | 164.28 ± 0.25 | 174.11 ± 0.26 | -5.65% |
| 256 | 9990.44 ± 32.31 | 4683.14 ± 17.07 | +113.33% | 163.88 ± 0.19 | 166.13 ± 0.47 | -1.35% |
| 512 | 14535.34 ± 46.80 | 5168.81 ± 11.22 | +181.21% | 163.04 ± 0.11 | 164.30 ± 0.70 | -0.76% |
| 1024 | 14834.25 ± 89.26 | 4617.10 ± 4.29 | +221.29% | 162.56 ± 0.15 | 163.30 ± 1.23 | -0.46% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
