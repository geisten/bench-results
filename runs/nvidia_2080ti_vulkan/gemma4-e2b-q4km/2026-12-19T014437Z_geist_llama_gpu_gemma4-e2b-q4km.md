# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5920.44 ± 31.24 | 3799.02 ± 7.95 | +55.84% | 163.74 ± 0.45 | 173.99 ± 0.13 | -5.89% |
| 256 | 9975.45 ± 29.83 | 4662.18 ± 13.91 | +113.97% | 163.68 ± 0.16 | 165.46 ± 0.60 | -1.08% |
| 512 | 14520.53 ± 74.18 | 5142.62 ± 5.16 | +182.36% | 163.00 ± 0.17 | 165.11 ± 0.74 | -1.28% |
| 1024 | 14809.03 ± 24.18 | 4595.88 ± 6.54 | +222.22% | 162.45 ± 0.28 | 163.74 ± 1.05 | -0.79% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
