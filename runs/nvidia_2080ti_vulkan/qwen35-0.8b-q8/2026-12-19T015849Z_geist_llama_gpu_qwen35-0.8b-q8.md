# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8893.83 ± 22.62 | 7487.27 ± 1093.83 | +18.79% | 327.83 ± 0.93 | 311.68 ± 0.55 | +5.18% |
| 256 | 11966.84 ± 36.05 | 11558.15 ± 37.00 | +3.54% | 328.66 ± 0.35 | 292.13 ± 0.24 | +12.50% |
| 512 | 15279.71 ± 8.67 | 12212.90 ± 21.90 | +25.11% | 328.46 ± 0.43 | 291.14 ± 0.94 | +12.82% |
| 1024 | 15073.56 ± 18.88 | 11836.05 ± 32.55 | +27.35% | 326.94 ± 0.22 | 289.39 ± 1.78 | +12.98% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
