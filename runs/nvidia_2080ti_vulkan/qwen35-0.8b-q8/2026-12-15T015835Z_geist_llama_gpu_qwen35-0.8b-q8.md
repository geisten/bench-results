# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8897.23 ± 28.54 | 8085.69 ± 569.26 | +10.04% | 327.57 ± 1.82 | 310.81 ± 0.67 | +5.39% |
| 256 | 11957.87 ± 17.90 | 10936.00 ± 616.40 | +9.34% | 328.48 ± 0.60 | 284.66 ± 2.47 | +15.39% |
| 512 | 15229.48 ± 18.79 | 12193.40 ± 19.20 | +24.90% | 327.92 ± 0.35 | 283.75 ± 2.27 | +15.57% |
| 1024 | 15004.98 ± 7.25 | 11828.20 ± 23.35 | +26.86% | 326.47 ± 0.20 | 282.52 ± 1.57 | +15.56% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
