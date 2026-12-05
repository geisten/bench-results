# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5910.63 ± 62.03 | 3793.64 ± 33.58 | +55.80% | 162.90 ± 1.57 | 173.65 ± 1.10 | -6.19% |
| 256 | 9963.42 ± 73.71 | 4666.03 ± 17.45 | +113.53% | 164.14 ± 0.83 | 165.47 ± 0.64 | -0.80% |
| 512 | 14393.14 ± 128.18 | 5135.74 ± 8.45 | +180.25% | 163.35 ± 0.26 | 163.80 ± 0.61 | -0.27% |
| 1024 | 14756.11 ± 63.28 | 4600.44 ± 18.03 | +220.75% | 162.46 ± 0.20 | 163.00 ± 1.57 | -0.33% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
