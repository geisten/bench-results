# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8918.62 ± 23.37 | 7509.59 ± 1143.12 | +18.76% | 328.82 ± 2.15 | 311.95 ± 0.21 | +5.41% |
| 256 | 11988.67 ± 26.09 | 11520.30 ± 49.35 | +4.07% | 329.45 ± 0.68 | 291.85 ± 1.89 | +12.89% |
| 512 | 15257.17 ± 16.12 | 12090.15 ± 40.00 | +26.20% | 329.07 ± 0.34 | 291.47 ± 1.07 | +12.90% |
| 1024 | 15020.06 ± 13.10 | 11913.25 ± 27.85 | +26.08% | 327.36 ± 0.18 | 288.34 ± 4.40 | +13.53% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
