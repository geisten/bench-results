# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5912.94 ± 45.68 | 3774.35 ± 36.18 | +56.66% | 163.26 ± 1.16 | 174.22 ± 0.72 | -6.29% |
| 256 | 9939.13 ± 86.82 | 4646.98 ± 28.47 | +113.88% | 163.90 ± 0.62 | 164.99 ± 0.64 | -0.66% |
| 512 | 14317.67 ± 182.79 | 5136.02 ± 13.87 | +178.77% | 163.08 ± 1.38 | 164.71 ± 0.69 | -0.99% |
| 1024 | 14746.99 ± 84.07 | 4606.76 ± 12.32 | +220.12% | 162.20 ± 0.44 | 163.33 ± 1.51 | -0.69% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
