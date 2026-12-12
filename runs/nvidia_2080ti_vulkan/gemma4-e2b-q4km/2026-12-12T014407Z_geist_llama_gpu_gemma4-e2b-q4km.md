# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5925.24 ± 32.82 | 3804.38 ± 8.28 | +55.75% | 163.80 ± 0.34 | 173.97 ± 0.15 | -5.85% |
| 256 | 9982.45 ± 11.30 | 4670.11 ± 10.77 | +113.75% | 163.72 ± 0.10 | 165.67 ± 0.95 | -1.18% |
| 512 | 14445.37 ± 75.77 | 5139.95 ± 11.55 | +181.04% | 162.90 ± 0.25 | 164.36 ± 0.90 | -0.89% |
| 1024 | 14819.75 ± 69.50 | 4604.54 ± 9.91 | +221.85% | 162.47 ± 0.26 | 163.49 ± 0.87 | -0.63% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
