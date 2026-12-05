# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1681.96 ± 19.62 | 977.68 ± 1.13 | +72.04% | 81.06 ± 0.72 | 68.42 ± 0.90 | +18.47% |
| 256 | 1711.72 ± 19.20 | 1008.05 ± 11.24 | +69.81% | 80.89 ± 0.50 | 69.59 ± 0.85 | +16.23% |
| 512 | 1714.51 ± 8.63 | 1007.10 ± 18.43 | +70.24% | 80.96 ± 0.50 | 68.75 ± 0.74 | +17.75% |
| 1024 | 1709.44 ± 13.25 | 991.76 ± 21.82 | +72.37% | 80.26 ± 0.84 | 67.83 ± 0.56 | +18.33% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
