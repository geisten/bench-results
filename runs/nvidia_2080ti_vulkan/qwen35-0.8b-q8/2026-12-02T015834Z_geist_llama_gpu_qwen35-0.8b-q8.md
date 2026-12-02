# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8929.51 ± 36.74 | 7760.74 ± 852.56 | +15.06% | 328.49 ± 3.09 | 310.08 ± 2.03 | +5.94% |
| 256 | 11967.12 ± 95.26 | 10696.60 ± 836.40 | +11.88% | 329.14 ± 1.18 | 282.61 ± 4.20 | +16.47% |
| 512 | 15260.58 ± 24.56 | 12054.55 ± 8.60 | +26.60% | 329.00 ± 1.26 | 285.22 ± 3.13 | +15.35% |
| 1024 | 15062.01 ± 48.93 | 11883.70 ± 18.80 | +26.75% | 327.05 ± 0.46 | 285.70 ± 4.44 | +14.48% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
