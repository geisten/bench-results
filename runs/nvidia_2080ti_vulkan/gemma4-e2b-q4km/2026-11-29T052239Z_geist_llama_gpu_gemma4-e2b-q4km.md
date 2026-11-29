# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5849.51 ± 102.32 | 3806.82 ± 9.50 | +53.66% | 163.92 ± 0.75 | 173.68 ± 1.03 | -5.62% |
| 256 | 9908.34 ± 64.59 | 4668.90 ± 21.08 | +112.22% | 163.86 ± 0.29 | 166.70 ± 0.70 | -1.70% |
| 512 | 14326.29 ± 110.96 | 5169.08 ± 14.43 | +177.15% | 163.08 ± 0.49 | 165.48 ± 0.94 | -1.45% |
| 1024 | 14769.94 ± 52.61 | 4615.18 ± 13.14 | +220.03% | 162.43 ± 0.27 | 163.25 ± 1.06 | -0.51% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
