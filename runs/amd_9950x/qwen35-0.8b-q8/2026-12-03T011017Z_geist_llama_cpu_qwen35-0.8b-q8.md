# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1673.90 ± 10.27 | 970.47 ± 10.90 | +72.48% | 80.07 ± 0.49 | 69.32 ± 0.69 | +15.50% |
| 256 | 1713.25 ± 13.04 | 1005.17 ± 9.99 | +70.44% | 79.96 ± 0.73 | 68.65 ± 0.31 | +16.47% |
| 512 | 1726.06 ± 12.20 | 1015.59 ± 15.45 | +69.96% | 79.98 ± 0.48 | 68.65 ± 0.71 | +16.50% |
| 1024 | 1699.01 ± 13.07 | 1008.29 ± 18.08 | +68.50% | 79.46 ± 0.81 | 68.55 ± 0.69 | +15.91% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
