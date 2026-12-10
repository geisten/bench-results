# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5942.63 ± 39.50 | 3806.05 ± 7.27 | +56.14% | 164.06 ± 0.97 | 173.92 ± 0.49 | -5.67% |
| 256 | 9983.82 ± 13.65 | 4664.80 ± 20.84 | +114.02% | 164.16 ± 0.07 | 166.01 ± 1.31 | -1.11% |
| 512 | 14470.68 ± 82.02 | 5146.03 ± 8.37 | +181.20% | 163.42 ± 0.17 | 165.20 ± 0.67 | -1.08% |
| 1024 | 14783.37 ± 25.98 | 4608.83 ± 7.41 | +220.76% | 162.87 ± 0.10 | 163.18 ± 0.82 | -0.19% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
