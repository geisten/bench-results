# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5938.87 ± 21.96 | 3807.56 ± 15.23 | +55.98% | 163.98 ± 0.47 | 174.01 ± 0.27 | -5.76% |
| 256 | 9988.10 ± 55.66 | 4657.68 ± 12.49 | +114.44% | 163.75 ± 0.53 | 166.17 ± 0.90 | -1.46% |
| 512 | 14434.70 ± 93.21 | 5145.57 ± 6.19 | +180.53% | 162.87 ± 0.18 | 165.56 ± 0.58 | -1.63% |
| 1024 | 14761.85 ± 39.76 | 4603.28 ± 7.61 | +220.68% | 162.21 ± 0.20 | 163.07 ± 0.54 | -0.53% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
