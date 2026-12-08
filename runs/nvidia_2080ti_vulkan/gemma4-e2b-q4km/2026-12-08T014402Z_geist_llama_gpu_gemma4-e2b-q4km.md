# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5940.80 ± 14.89 | 3796.89 ± 16.24 | +56.46% | 164.35 ± 0.37 | 174.02 ± 0.46 | -5.56% |
| 256 | 9984.40 ± 72.17 | 4664.79 ± 15.61 | +114.04% | 164.14 ± 0.19 | 166.32 ± 1.05 | -1.31% |
| 512 | 14520.92 ± 22.06 | 5139.78 ± 9.70 | +182.52% | 163.43 ± 0.18 | 164.74 ± 0.43 | -0.80% |
| 1024 | 14741.56 ± 43.87 | 4593.50 ± 9.82 | +220.92% | 162.88 ± 0.10 | 163.26 ± 1.29 | -0.23% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
