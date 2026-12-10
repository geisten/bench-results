# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8914.58 ± 38.97 | 7474.97 ± 1134.18 | +19.26% | 328.54 ± 0.69 | 311.22 ± 1.00 | +5.57% |
| 256 | 12014.84 ± 29.38 | 11512.25 ± 100.75 | +4.37% | 329.44 ± 0.16 | 283.97 ± 1.77 | +16.01% |
| 512 | 15295.22 ± 16.00 | 12168.40 ± 20.25 | +25.70% | 329.06 ± 0.69 | 283.55 ± 1.05 | +16.05% |
| 1024 | 15074.12 ± 38.04 | 11867.60 ± 18.85 | +27.02% | 327.72 ± 0.74 | 282.74 ± 3.20 | +15.91% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
