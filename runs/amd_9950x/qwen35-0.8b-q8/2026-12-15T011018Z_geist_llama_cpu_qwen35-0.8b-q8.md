# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1630.59 ± 20.47 | 983.03 ± 4.74 | +65.87% | 81.21 ± 0.51 | 68.36 ± 0.17 | +18.80% |
| 256 | 1654.58 ± 12.75 | 1001.88 ± 7.63 | +65.15% | 81.23 ± 0.34 | 68.22 ± 0.58 | +19.07% |
| 512 | 1658.28 ± 3.79 | 1030.15 ± 12.66 | +60.97% | 81.16 ± 0.35 | 68.90 ± 1.46 | +17.79% |
| 1024 | 1652.04 ± 16.59 | 1012.62 ± 14.60 | +63.14% | 80.97 ± 0.51 | 67.88 ± 0.93 | +19.29% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
