# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5869.17 ± 88.90 | 3755.70 ± 62.73 | +56.27% | 164.03 ± 0.85 | 172.59 ± 1.85 | -4.96% |
| 256 | 9978.20 ± 52.16 | 4660.85 ± 22.90 | +114.09% | 164.17 ± 0.52 | 164.53 ± 0.76 | -0.22% |
| 512 | 14504.04 ± 86.38 | 5145.83 ± 17.11 | +181.86% | 163.42 ± 0.38 | 163.82 ± 0.41 | -0.25% |
| 1024 | 14740.07 ± 99.01 | 4594.61 ± 14.31 | +220.81% | 162.34 ± 0.29 | 162.88 ± 1.08 | -0.33% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
