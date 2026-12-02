# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5911.56 ± 41.65 | 3814.05 ± 16.06 | +54.99% | 163.69 ± 0.83 | 173.64 ± 0.59 | -5.73% |
| 256 | 9836.71 ± 119.86 | 4677.01 ± 25.58 | +110.32% | 163.88 ± 0.75 | 166.23 ± 1.10 | -1.41% |
| 512 | 14311.49 ± 49.84 | 5152.39 ± 15.44 | +177.76% | 163.11 ± 0.31 | 164.56 ± 1.47 | -0.88% |
| 1024 | 14839.61 ± 25.53 | 4597.34 ± 16.68 | +222.79% | 162.36 ± 0.33 | 163.25 ± 1.00 | -0.55% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
