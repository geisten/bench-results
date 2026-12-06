# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1680.54 ± 16.39 | 985.23 ± 7.41 | +70.57% | 80.36 ± 1.23 | 68.86 ± 0.28 | +16.71% |
| 256 | 1712.41 ± 11.54 | 1011.89 ± 11.57 | +69.23% | 81.13 ± 0.54 | 70.27 ± 0.58 | +15.46% |
| 512 | 1727.49 ± 9.76 | 1028.41 ± 11.74 | +67.98% | 81.14 ± 0.63 | 68.42 ± 0.26 | +18.59% |
| 1024 | 1723.08 ± 8.34 | 1032.25 ± 12.29 | +66.92% | 80.75 ± 0.67 | 68.03 ± 0.24 | +18.70% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
