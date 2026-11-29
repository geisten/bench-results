# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8861.77 ± 116.59 | 8241.44 ± 430.63 | +7.53% | 323.25 ± 5.92 | 310.51 ± 1.82 | +4.10% |
| 256 | 11982.49 ± 74.22 | 11145.20 ± 453.30 | +7.51% | 329.37 ± 0.22 | 291.33 ± 1.73 | +13.06% |
| 512 | 15273.33 ± 38.03 | 12106.80 ± 34.60 | +26.15% | 327.75 ± 1.49 | 284.47 ± 1.72 | +15.21% |
| 1024 | 14995.86 ± 48.15 | 11869.35 ± 13.40 | +26.34% | 327.14 ± 1.60 | 286.46 ± 4.47 | +14.20% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
