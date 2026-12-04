# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5937.61 ± 16.01 | 3806.35 ± 14.45 | +55.99% | 163.32 ± 1.29 | 173.95 ± 0.83 | -6.11% |
| 256 | 9970.90 ± 99.52 | 4642.74 ± 22.64 | +114.76% | 164.50 ± 0.57 | 165.03 ± 0.70 | -0.32% |
| 512 | 14470.65 ± 86.18 | 5144.62 ± 16.57 | +181.28% | 163.40 ± 0.36 | 164.36 ± 0.59 | -0.59% |
| 1024 | 14776.55 ± 89.93 | 4605.60 ± 23.03 | +220.84% | 162.06 ± 0.40 | 162.96 ± 1.95 | -0.55% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
