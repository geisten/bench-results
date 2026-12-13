# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8920.80 ± 36.20 | 7522.33 ± 1141.10 | +18.59% | 328.02 ± 0.38 | 311.03 ± 0.88 | +5.46% |
| 256 | 11967.96 ± 42.50 | 11551.05 ± 78.70 | +3.61% | 328.82 ± 0.12 | 283.04 ± 0.85 | +16.17% |
| 512 | 15277.65 ± 15.74 | 12208.05 ± 21.60 | +25.14% | 328.40 ± 0.25 | 284.43 ± 3.43 | +15.46% |
| 1024 | 15004.43 ± 14.19 | 11875.80 ± 24.45 | +26.34% | 326.88 ± 0.11 | 288.64 ± 2.96 | +13.25% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
