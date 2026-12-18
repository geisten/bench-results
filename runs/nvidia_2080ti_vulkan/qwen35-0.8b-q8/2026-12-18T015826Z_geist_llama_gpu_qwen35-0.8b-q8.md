# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8898.48 ± 46.32 | 8323.33 ± 297.49 | +6.91% | 327.74 ± 0.48 | 311.62 ± 0.54 | +5.17% |
| 256 | 11987.34 ± 56.32 | 11434.30 ± 91.60 | +4.84% | 328.46 ± 0.26 | 291.63 ± 1.34 | +12.63% |
| 512 | 15280.85 ± 14.61 | 12186.80 ± 16.55 | +25.39% | 328.30 ± 0.29 | 284.40 ± 3.15 | +15.44% |
| 1024 | 15005.20 ± 26.52 | 11840.00 ± 24.90 | +26.73% | 326.52 ± 0.28 | 281.31 ± 1.17 | +16.07% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
