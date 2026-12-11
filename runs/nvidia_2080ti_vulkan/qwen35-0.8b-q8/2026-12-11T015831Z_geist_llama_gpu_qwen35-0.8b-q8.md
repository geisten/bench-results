# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8920.80 ± 40.60 | 7491.03 ± 1132.75 | +19.09% | 327.74 ± 0.42 | 311.15 ± 0.74 | +5.33% |
| 256 | 11946.21 ± 91.61 | 11502.40 ± 49.95 | +3.86% | 328.64 ± 0.21 | 289.00 ± 3.79 | +13.72% |
| 512 | 15269.00 ± 23.24 | 12173.10 ± 7.75 | +25.43% | 328.13 ± 0.38 | 290.22 ± 2.83 | +13.06% |
| 1024 | 15035.50 ± 34.30 | 11844.75 ± 10.65 | +26.94% | 326.61 ± 0.22 | 287.85 ± 2.31 | +13.47% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
