# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8881.21 ± 66.72 | 8445.49 ± 245.22 | +5.16% | 328.81 ± 1.65 | 310.57 ± 1.70 | +5.87% |
| 256 | 11971.29 ± 79.17 | 11308.85 ± 284.35 | +5.86% | 328.78 ± 0.77 | 285.05 ± 3.19 | +15.34% |
| 512 | 15262.62 ± 22.78 | 12095.50 ± 42.35 | +26.18% | 328.59 ± 1.17 | 287.66 ± 3.94 | +14.23% |
| 1024 | 15035.06 ± 31.50 | 11874.90 ± 16.45 | +26.61% | 326.84 ± 2.13 | 287.76 ± 3.72 | +13.58% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
