# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5910.06 ± 52.03 | 3794.72 ± 19.05 | +55.74% | 163.79 ± 0.68 | 173.90 ± 0.14 | -5.81% |
| 256 | 9968.07 ± 39.75 | 4667.67 ± 14.95 | +113.56% | 163.73 ± 0.08 | 166.30 ± 1.12 | -1.55% |
| 512 | 14505.48 ± 55.30 | 5149.61 ± 13.93 | +181.68% | 163.03 ± 0.08 | 165.18 ± 0.98 | -1.30% |
| 1024 | 14768.45 ± 54.64 | 4601.50 ± 10.65 | +220.95% | 162.44 ± 0.13 | 163.19 ± 0.76 | -0.46% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
