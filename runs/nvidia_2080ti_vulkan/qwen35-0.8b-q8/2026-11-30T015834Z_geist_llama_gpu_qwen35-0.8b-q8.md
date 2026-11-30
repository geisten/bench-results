# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8829.29 ± 113.01 | 7518.14 ± 1137.63 | +17.44% | 327.85 ± 1.94 | 310.31 ± 1.66 | +5.65% |
| 256 | 11889.28 ± 58.79 | 11435.20 ± 155.75 | +3.97% | 328.85 ± 0.69 | 288.04 ± 5.48 | +14.17% |
| 512 | 15276.29 ± 29.23 | 12072.55 ± 35.80 | +26.54% | 326.64 ± 2.24 | 283.85 ± 2.22 | +15.08% |
| 1024 | 15025.90 ± 55.38 | 11820.20 ± 47.70 | +27.12% | 327.36 ± 1.11 | 281.62 ± 1.69 | +16.24% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
