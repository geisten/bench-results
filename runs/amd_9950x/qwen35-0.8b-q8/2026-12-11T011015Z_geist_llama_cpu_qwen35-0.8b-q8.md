# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1637.65 ± 18.68 | 977.93 ± 3.34 | +67.46% | 82.12 ± 0.21 | 69.15 ± 0.77 | +18.77% |
| 256 | 1662.54 ± 16.75 | 1011.72 ± 5.33 | +64.33% | 81.67 ± 0.21 | 69.19 ± 0.40 | +18.04% |
| 512 | 1675.34 ± 11.06 | 1030.95 ± 5.08 | +62.50% | 81.76 ± 0.22 | 69.96 ± 0.82 | +16.86% |
| 1024 | 1663.96 ± 5.16 | 1035.15 ± 6.29 | +60.75% | 81.32 ± 0.26 | 68.83 ± 0.53 | +18.14% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
