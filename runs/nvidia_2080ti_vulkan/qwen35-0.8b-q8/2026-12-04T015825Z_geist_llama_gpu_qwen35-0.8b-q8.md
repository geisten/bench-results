# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8929.82 ± 35.65 | 7405.20 ± 1039.84 | +20.59% | 329.50 ± 1.77 | 307.86 ± 2.86 | +7.03% |
| 256 | 11963.18 ± 45.95 | 11179.75 ± 414.40 | +7.01% | 329.21 ± 1.36 | 283.63 ± 2.17 | +16.07% |
| 512 | 15252.17 ± 25.72 | 12101.15 ± 23.50 | +26.04% | 327.45 ± 1.15 | 288.20 ± 3.89 | +13.62% |
| 1024 | 15018.85 ± 40.75 | 11826.45 ± 19.45 | +26.99% | 327.44 ± 0.58 | 288.28 ± 3.07 | +13.59% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
