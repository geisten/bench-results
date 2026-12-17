# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8913.38 ± 34.75 | 8345.51 ± 321.08 | +6.80% | 327.40 ± 0.71 | 311.12 ± 0.77 | +5.23% |
| 256 | 11926.40 ± 25.01 | 11590.00 ± 53.80 | +2.90% | 327.95 ± 0.53 | 283.80 ± 1.33 | +15.55% |
| 512 | 15257.39 ± 20.66 | 12209.30 ± 66.70 | +24.97% | 328.00 ± 0.22 | 284.11 ± 1.91 | +15.45% |
| 1024 | 14990.48 ± 20.05 | 11840.45 ± 27.75 | +26.60% | 326.60 ± 0.31 | 285.46 ± 3.61 | +14.41% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
