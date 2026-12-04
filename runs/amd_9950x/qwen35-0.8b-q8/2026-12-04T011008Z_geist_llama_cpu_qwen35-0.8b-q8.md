# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1685.67 ± 11.39 | 976.92 ± 4.80 | +72.55% | 80.64 ± 0.40 | 68.31 ± 0.57 | +18.05% |
| 256 | 1698.41 ± 28.44 | 1003.68 ± 11.63 | +69.22% | 80.71 ± 0.67 | 68.42 ± 0.45 | +17.97% |
| 512 | 1725.39 ± 9.03 | 1023.24 ± 11.27 | +68.62% | 80.52 ± 0.70 | 67.82 ± 0.59 | +18.73% |
| 1024 | 1701.34 ± 24.98 | 1014.63 ± 8.78 | +67.68% | 79.74 ± 0.19 | 67.05 ± 0.27 | +18.94% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
