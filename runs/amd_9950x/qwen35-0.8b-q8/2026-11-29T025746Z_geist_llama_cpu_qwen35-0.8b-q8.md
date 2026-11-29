# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1594.57 ± 107.95 | 985.51 ± 7.02 | +61.80% | 79.24 ± 1.29 | 68.28 ± 0.85 | +16.06% |
| 256 | 1695.55 ± 19.80 | 998.38 ± 15.62 | +69.83% | 79.39 ± 0.65 | 67.84 ± 0.62 | +17.02% |
| 512 | 1716.97 ± 13.12 | 994.47 ± 27.44 | +72.65% | 79.82 ± 1.29 | 67.49 ± 0.36 | +18.27% |
| 1024 | 1708.48 ± 11.09 | 996.02 ± 17.20 | +71.53% | 80.04 ± 0.76 | 67.37 ± 0.75 | +18.80% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
