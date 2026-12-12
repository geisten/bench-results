# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8936.37 ± 42.93 | 8442.17 ± 210.59 | +5.85% | 327.78 ± 0.64 | 311.50 ± 0.33 | +5.23% |
| 256 | 11994.00 ± 36.97 | 11538.30 ± 65.65 | +3.95% | 328.49 ± 0.14 | 291.76 ± 0.92 | +12.59% |
| 512 | 15285.18 ± 12.77 | 12188.95 ± 17.45 | +25.40% | 327.99 ± 0.53 | 290.41 ± 0.78 | +12.94% |
| 1024 | 15058.06 ± 22.59 | 11869.80 ± 24.15 | +26.86% | 326.76 ± 0.38 | 285.49 ± 4.26 | +14.46% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
