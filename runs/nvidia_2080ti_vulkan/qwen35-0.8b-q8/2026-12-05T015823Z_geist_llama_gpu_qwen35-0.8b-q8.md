# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8811.72 ± 149.65 | 7953.80 ± 642.79 | +10.79% | 328.16 ± 1.25 | 309.90 ± 1.36 | +5.89% |
| 256 | 11955.91 ± 84.85 | 10781.80 ± 656.00 | +10.89% | 328.90 ± 0.80 | 290.30 ± 2.51 | +13.30% |
| 512 | 15265.81 ± 32.16 | 12043.35 ± 62.30 | +26.76% | 328.52 ± 0.68 | 283.82 ± 3.20 | +15.75% |
| 1024 | 15009.82 ± 12.11 | 11812.85 ± 27.45 | +27.06% | 326.68 ± 0.51 | 289.00 ± 1.27 | +13.04% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
