# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1673.46 ± 21.89 | 979.87 ± 9.98 | +70.78% | 81.67 ± 0.30 | 69.52 ± 0.30 | +17.47% |
| 256 | 1713.62 ± 14.75 | 1012.56 ± 9.19 | +69.24% | 81.50 ± 0.37 | 69.64 ± 0.67 | +17.03% |
| 512 | 1723.22 ± 11.53 | 1029.53 ± 17.63 | +67.38% | 81.21 ± 0.26 | 70.27 ± 0.51 | +15.57% |
| 1024 | 1713.02 ± 9.33 | 1019.62 ± 16.45 | +68.01% | 80.78 ± 0.10 | 68.99 ± 0.70 | +17.08% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
