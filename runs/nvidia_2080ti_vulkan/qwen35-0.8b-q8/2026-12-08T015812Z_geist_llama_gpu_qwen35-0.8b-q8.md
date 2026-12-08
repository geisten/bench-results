# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8905.90 ± 36.71 | 7505.21 ± 1143.73 | +18.66% | 329.25 ± 0.38 | 311.57 ± 0.41 | +5.67% |
| 256 | 12025.28 ± 36.33 | 11552.15 ± 85.40 | +4.10% | 329.66 ± 0.16 | 291.32 ± 1.75 | +13.16% |
| 512 | 15270.37 ± 23.69 | 12189.50 ± 28.40 | +25.27% | 329.09 ± 0.38 | 284.09 ± 2.81 | +15.84% |
| 1024 | 15073.01 ± 6.99 | 11852.05 ± 24.35 | +27.18% | 327.48 ± 0.07 | 286.35 ± 3.55 | +14.36% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
