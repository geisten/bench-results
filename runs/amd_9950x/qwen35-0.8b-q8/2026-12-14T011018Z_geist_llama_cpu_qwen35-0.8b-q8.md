# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1636.19 ± 22.95 | 982.57 ± 6.18 | +66.52% | 81.22 ± 1.10 | 68.84 ± 0.97 | +17.98% |
| 256 | 1662.14 ± 23.29 | 1001.68 ± 5.20 | +65.94% | 80.28 ± 0.74 | 68.26 ± 0.38 | +17.61% |
| 512 | 1671.87 ± 11.46 | 1025.92 ± 6.86 | +62.96% | 80.81 ± 1.00 | 67.79 ± 0.35 | +19.21% |
| 1024 | 1654.88 ± 14.55 | 1006.51 ± 7.61 | +64.42% | 80.04 ± 0.82 | 67.43 ± 0.28 | +18.70% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
