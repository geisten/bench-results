# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8920.79 ± 21.14 | 8293.34 ± 382.23 | +7.57% | 327.73 ± 0.39 | 311.54 ± 0.50 | +5.20% |
| 256 | 11993.20 ± 51.60 | 11140.50 ± 486.30 | +7.65% | 328.57 ± 0.61 | 288.13 ± 4.77 | +14.03% |
| 512 | 15266.72 ± 15.04 | 12175.00 ± 45.05 | +25.39% | 328.19 ± 0.98 | 283.84 ± 1.15 | +15.62% |
| 1024 | 15059.38 ± 11.29 | 11839.05 ± 31.20 | +27.20% | 326.69 ± 0.30 | 283.97 ± 3.82 | +15.04% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
