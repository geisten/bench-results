# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1642.62 ± 28.16 | 988.61 ± 10.50 | +66.15% | 81.84 ± 0.77 | 69.08 ± 0.43 | +18.48% |
| 256 | 1666.09 ± 21.94 | 1005.79 ± 14.32 | +65.65% | 81.45 ± 0.67 | 68.89 ± 0.71 | +18.23% |
| 512 | 1673.14 ± 6.13 | 1029.56 ± 24.98 | +62.51% | 81.57 ± 0.38 | 68.27 ± 0.30 | +19.48% |
| 1024 | 1666.37 ± 8.72 | 1018.64 ± 7.71 | +63.59% | 80.87 ± 0.68 | 68.14 ± 0.55 | +18.68% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
