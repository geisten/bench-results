# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1650.05 ± 26.51 | 983.14 ± 8.76 | +67.83% | 80.72 ± 0.56 | 69.78 ± 0.83 | +15.68% |
| 256 | 1656.37 ± 33.71 | 1009.06 ± 6.09 | +64.15% | 81.23 ± 0.38 | 69.13 ± 1.19 | +17.50% |
| 512 | 1662.13 ± 7.85 | 1023.29 ± 25.26 | +62.43% | 81.27 ± 0.76 | 70.18 ± 0.34 | +15.79% |
| 1024 | 1666.27 ± 7.21 | 1018.36 ± 13.07 | +63.62% | 80.69 ± 0.80 | 68.75 ± 0.76 | +17.36% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
