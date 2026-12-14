# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5934.58 ± 32.09 | 3813.30 ± 7.97 | +55.63% | 164.14 ± 0.38 | 173.98 ± 0.41 | -5.66% |
| 256 | 9981.29 ± 46.54 | 4660.25 ± 13.56 | +114.18% | 163.78 ± 0.49 | 166.93 ± 0.63 | -1.89% |
| 512 | 14524.41 ± 55.21 | 5143.51 ± 4.47 | +182.38% | 163.14 ± 0.20 | 165.08 ± 0.87 | -1.18% |
| 1024 | 14787.32 ± 22.33 | 4604.89 ± 4.08 | +221.12% | 162.55 ± 0.28 | 164.05 ± 0.90 | -0.92% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
