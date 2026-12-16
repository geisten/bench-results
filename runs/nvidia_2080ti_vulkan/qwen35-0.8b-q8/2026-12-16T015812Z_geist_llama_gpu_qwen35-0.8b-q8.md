# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8904.04 ± 31.38 | 7478.22 ± 1123.31 | +19.07% | 327.83 ± 0.82 | 311.22 ± 0.72 | +5.34% |
| 256 | 12021.60 ± 38.92 | 11534.40 ± 46.40 | +4.22% | 328.63 ± 0.38 | 288.32 ± 3.15 | +13.98% |
| 512 | 15275.15 ± 17.33 | 12233.20 ± 43.00 | +24.87% | 328.40 ± 0.58 | 283.93 ± 2.71 | +15.66% |
| 1024 | 15091.23 ± 19.00 | 11819.30 ± 11.40 | +27.68% | 326.76 ± 0.17 | 288.94 ± 2.96 | +13.09% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
