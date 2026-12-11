# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5928.81 ± 29.81 | 3800.26 ± 9.66 | +56.01% | 163.80 ± 0.33 | 173.90 ± 0.26 | -5.81% |
| 256 | 9946.85 ± 59.60 | 4663.65 ± 7.64 | +113.28% | 163.71 ± 0.17 | 166.17 ± 0.75 | -1.48% |
| 512 | 14482.93 ± 81.97 | 5141.16 ± 12.10 | +181.71% | 163.04 ± 0.18 | 164.86 ± 0.93 | -1.10% |
| 1024 | 14804.43 ± 75.38 | 4601.66 ± 6.78 | +221.72% | 162.25 ± 0.24 | 163.45 ± 1.55 | -0.73% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
