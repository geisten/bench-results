# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1690.34 ± 13.44 | 976.17 ± 5.62 | +73.16% | 81.07 ± 0.51 | 69.60 ± 0.47 | +16.47% |
| 256 | 1710.97 ± 18.38 | 993.38 ± 16.27 | +72.24% | 81.05 ± 0.51 | 69.64 ± 0.45 | +16.38% |
| 512 | 1694.29 ± 31.47 | 1020.58 ± 12.69 | +66.01% | 80.88 ± 0.49 | 68.14 ± 0.43 | +18.70% |
| 1024 | 1702.82 ± 8.49 | 1013.37 ± 14.85 | +68.04% | 80.66 ± 0.32 | 67.86 ± 0.38 | +18.86% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
