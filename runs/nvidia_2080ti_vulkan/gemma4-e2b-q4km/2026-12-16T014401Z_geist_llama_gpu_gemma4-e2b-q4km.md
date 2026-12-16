# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5923.46 ± 54.51 | 3815.06 ± 11.38 | +55.27% | 163.86 ± 0.19 | 173.81 ± 0.47 | -5.73% |
| 256 | 9966.92 ± 26.39 | 4674.24 ± 9.16 | +113.23% | 163.78 ± 0.06 | 166.20 ± 0.97 | -1.46% |
| 512 | 14278.47 ± 143.21 | 5153.40 ± 4.53 | +177.07% | 163.26 ± 0.38 | 165.47 ± 0.47 | -1.33% |
| 1024 | 14794.38 ± 78.03 | 4606.44 ± 8.91 | +221.17% | 162.38 ± 0.17 | 162.82 ± 1.18 | -0.27% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
